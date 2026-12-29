---
title: 'A prompt change passed CI but broke production behaviour: the suite was cache-on-miss — diagnose it and set the miss policy'
group: AI Product Manager
order: 307
---

# A prompt change passed CI but broke production behaviour: the suite was cache-on-miss — diagnose it and set the miss policy

> Category: Release policy / test-gate diagnosis · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Built from the agent test cassettes sweep (seed Bernard Tavares, 2026-12-28; creator claims author-claimed/unverified). Boundary: cassettes are recorded real responses served at the gateway so deterministic agent code runs offline — not hand-written mocks/test doubles (AI Eng 0107), not trace replay (SD 0485 scoring candidates against production traces), and not eval gates/golden sets scoring new live outputs. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

A prompt change shipped last week. CI was green, the eval dashboard barely moved, but production behaviour regressed: the agent started choosing the wrong tool on a common request class, and support tickets followed. Investigation shows the agent test suite uses recorded responses with cache-on-miss: when a request does not match a recording, the test calls the live model, stores the fresh answer, and asserts against it. Diagnose how green CI hid the regression, set the miss policy you would enforce, and roll it out without blocking the team. Address what green should prove, how cassettes pair with eval gates, and the metrics that would have caught this earlier.

## Angle

Cache-on-miss converts a regression gate into a self-approving cache: the changed prompt generated fresh answers that the assertions, written loosely, accepted. Fix is policy, not more tests — strict-miss on the PR gate, cache/record only as an explicit local mode, re-record diff as review artefact, live evals for model quality.

## Model solution — key points

- Reconstruct the masking mechanism precisely. The prompt edit changed every affected request, so recordings missed; cache-on-miss called the live model with the new prompt, stored the new answers, and the tests asserted properties loose enough to pass on the new behaviour (well-formed output, a tool was called) rather than the recorded behaviour (this tool, these arguments). Green therefore meant 'the new prompt produces plausible output', not 'behaviour is unchanged or the change was reviewed'. Worse, the cache then persisted the regressed answers as the new baseline, so even reverting the prompt would miss and re-cache — the evidence destroyed itself.

- Name why each existing signal stayed quiet. CI green: explained above. Eval dashboard flat: aggregate quality scores can hide a slice collapse — wrong-tool choice on one request class diluted by everything else, especially if graders score final text rather than trajectory/tool choice. No cost alarm: cache misses spent tokens in CI, but nobody owned that metric. No diff artefact: because re-recording was automatic and anonymous, there was no PR-visible record that expected behaviour had changed, so no human ever approved the new tool-choice pattern.

- Set the miss policy as a product decision. PR gate: strict-miss — replay only, no upstream object, no keys in CI, a miss fails with cassette name and request hash and the fix is an explicit re-record whose diff is reviewed like code. Local development: cache/record allowed behind an explicit command with a named cassette, because iteration speed matters and a human is present. Nightly/release: live evals against golden cases with slice-level thresholds, because cassettes cannot prove current model quality. Online: monitoring on tool-choice distribution and outcome metrics, because neither gate sees production inputs. One mechanism per question; the anti-pattern is one mode silently doing all of them.

- Define what green is allowed to mean, in writing. Cassette-green: deterministic code around the model — prompt construction, parsing, tool dispatch, retries, state — still behaves as recorded for recorded inputs. It does not mean the model still answers this way, the recorded answer was good, or unrecorded inputs are safe. Eval-green: quality on golden slices at a point in time. Ship decisions need both, labelled separately in the release checklist, so nobody reads a $0 replay suite as model assurance. This labelling is the PM artefact that prevents the next false-confidence incident.

- Roll out without blocking the team. First, instrument before enforcing: run strict-miss in report-only mode for a week, count misses by cause (intentional prompt change, volatile-field noise, stale cassette), and fix canonicalisation/fixtures so noise misses die. Then flip the PR gate to strict with a fast re-record path: one command, grouped diff, review sampled by risk, CODEOWNERS on cassette paths. Grandfather existing cassettes with recorded-at/owner/expiry stamps and a staleness sweep. Keep the local cache mode so developers keep speed; remove only its power to approve changes in CI. Communicate the one-sentence rule: a miss is a question for a human, not a cache fill.

- Add the metrics and governance that would have caught this. Miss rate after prompt changes and re-record churn as first-class signals (a spike with no corresponding reviewed diff is an incident); cassette age/coverage and share of suite replay-only; CI token spend, which should be zero on the PR gate — any spend is a policy breach alarm; slice-level evals by request class and tool choice, not just aggregate quality; live-drift delta between recorded expectations and fresh answers on a schedule. Governance: who may re-record/bless, separating 'prompt changed intentionally' from 'model drifted' in the diff review, and an escaped-regression review that asks which gate should have caught it and why it could not.

## Diagram

```text
Prompt change -> requests miss -> cache-on-miss calls live model
  -> fresh answers stored, loose assertions pass, baseline replaced
  -> CI green, aggregate eval flat, production regressed
  -> fix policy: PR strict-miss, local explicit record, nightly live
  -> metrics: miss rate, churn, CI spend = 0, slice evals
```

## Worked example

Hypothetical numbers, labelled as such: the prompt edit touched a hypothetical 180 recorded requests; all 180 missed, cache-on-miss spent a hypothetical $6 in CI tokens, and assertions passed on 179 fresh answers — including 23 where tool choice flipped. Under strict-miss, the same PR would have shown 180 named failures and a grouped re-record diff in which the 23 tool-choice flips were visible before merge; a slice eval on that request class would have shown tool-choice accuracy falling from a hypothetical 94% to 71% while aggregate quality moved 0.4 points. Numbers invented; invisible-baseline-replacement is the lesson.

## Alternates

- **Keep cache-on-miss but add strict assertions on tool choice/arguments.** Helps this incident class and is a reasonable interim step; loses as a policy because fresh answers still replace baselines unreviewed and CI still needs keys, network and spend — assertion strictness is not review.

- **Drop cassettes; live evals on every PR.** Right only if the suite is small, cheap and the provider is stable; loses determinism and speed, flakes return, and evals score quality rather than pinning shell behaviour — you need both gates, not either/or.

## Traps

- Treating green CI as model assurance when the model was called fresh and unreviewed — or not called at all.

- Fixing the incident by adding more tests while leaving cache-on-miss in place; the masking mechanism remains.

- Aggregate eval scores hiding a slice collapse in tool choice or a single request class.

- Anonymous auto-re-recording: no diff, no owner, no approval — baseline replacement as a side effect.

- Flipping to strict-miss overnight with noisy canonicalisation, so the team routes around the gate within a week.

## Follow-ups

**1. Engineers say strict-miss will slow every prompt tweak. Answer?**

Iteration stays fast locally with explicit record/cache; what changes is that merging requires a reviewed diff. Measure re-record review latency and keep it small with grouped diffs — the cost being removed was never speed, it was unreviewed approval.

**2. How do you tell intentional prompt change from silent model drift in a diff?**

Intentional change arrives with a prompt diff in the same PR and misses concentrated on affected requests; drift arrives with no code change, on the scheduled live comparison, often across unrelated cassettes after a snapshot/serving change. Require the PR to declare which it is.

**3. What should the release checklist show instead of one green tick?**

Separate labelled gates: cassette replay (shell, $0, PR), live eval slices (quality, nightly/release), drift check (recorded vs fresh), online monitors armed. Each with owner, timestamp and what it cannot prove.

**4. The cache already overwrote baselines with regressed answers. Recovery?**

Treat current cassettes as untrusted: revert or fix the prompt, re-record deliberately from the known-good configuration, review the full diff against production-incident cases added as new cassettes, and add those request classes to golden eval slices.

**5. When is cache-on-miss actually the right choice?**

Local iteration, assertion development, eval exploration — anywhere a human is present, spend is visible, and nothing merges on its say-so. The sin is cache semantics on a gate, not caching itself.

**6. Which single metric would you alert on first?**

CI token spend on the PR gate: it should be exactly zero under strict replay, so any spend proves the policy is breached before behaviour questions even start. Second: miss/re-record churn without reviewed diffs.

## Rubric (/100)

| Criterion | Points |
|---|---:|

| Diagnosis: masking mechanism and self-replacing baseline | 25 |

| Miss policy by gate (PR strict, local explicit, nightly live, online) | 25 |

| What green proves / false-confidence labelling | 15 |

| Rollout without blocking: report-only, noise fixes, re-record path | 15 |

| Metrics and governance (miss rate, churn, zero-spend alarm, slice evals) | 20 |

## Closing

My summary for leadership: CI did not fail to catch this — it was configured to approve it, because cache-on-miss let the changed prompt generate its own expected answers and stored them as the new baseline. The fix is a miss policy, not more tests: strict-miss replay on the PR gate so changes surface as reviewed diffs, explicit record only locally, live evals on slices for model quality, and a zero-token-spend alarm in CI. Green then means something specific at each gate, and nobody mistakes a replay suite for model assurance again. I would also close the loop on this incident specifically: add the regressed request class to the golden slices, re-record from the known-good configuration under review, and put the escaped-regression question — which gate should have caught this, and why could it not — into the release process permanently, so the policy survives the next prompt change and the next model snapshot.

## Sources

- Practice-style question built from the agent test cassettes sweep: Bernard Tavares seed, 2026-12-28, plus record/replay creator posts (claims author-claimed/unverified). No company attribution. — https://lnkd.in/p/d-EDp_pN

- RFC 8785, JSON Canonicalization Scheme (IETF, June 2020)

- VCR.py on PyPI — https://pypi.org/project/vcrpy/10.0.0/

- Anthropic, Demystifying evals for AI agents (Jan 2026) — https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents

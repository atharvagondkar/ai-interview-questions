---
title: 'Your agent test suite is flaky and expensive because every test calls the live model: design record/replay cassettes with strict-miss failures'
group: AI Engineering
order: 306
---

# Your agent test suite is flaky and expensive because every test calls the live model: design record/replay cassettes with strict-miss failures

> Category: Agent testing / record-replay cassettes · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Built from the agent test cassettes sweep (seed Bernard Tavares, 2026-12-28; creator claims author-claimed/unverified). Boundary: cassettes are recorded real responses served at the gateway so deterministic agent code runs offline — not hand-written mocks/test doubles (AI Eng 0107), not trace replay (SD 0485 scoring candidates against production traces), and not eval gates/golden sets scoring new live outputs. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Your team ships a multi-step support agent (model calls, two tools, retries and a circuit breaker around the model gateway). The CI suite calls the live model in every test: it is slow, costs real tokens, flakes on provider latency and sampling, and engineers have started re-running red builds until they go green. Design record/replay test cassettes that make the suite deterministic, offline and free in CI — and that fail, rather than silently adapt, when a prompt or tool schema changes. Cover gateway placement, canonical request identity, multi-step sequence matching, the re-record review workflow, and what the suite still does not prove.

## Angle

Replay as a gateway implementation with no upstream object (structural, not a flag), keyed by SHA256 of a versioned canonical request, strict-miss as the failure that makes prompt changes visible; cassettes prove the deterministic shell, live evals still prove model quality.

## Model solution — key points

- Name the failure first, then the mechanism. Live-model tests conflate three things: your deterministic code (prompt construction, parsing, tool dispatch, state, guardrails), the model's current behaviour, and provider availability. Cassettes separate them: record real request/response pairs once, replay them with no upstream call so the agent loop runs deterministically, offline, in seconds, for zero tokens. State the bounded claim up front — replay proves your code around the model still behaves as recorded, for recorded inputs; it proves nothing about whether the live model still answers that way or whether the recorded answer was good.

- Place the seam deliberately. Intercept at the model/tool gateway interface, not by mocking the agent function (that bypasses prompt construction and parsing — the exact code you need to test) and not only at raw HTTP (provider serialisation noise, header churn). Record mode wraps the real stack including retries and circuit breaker; replay sits below those policies so retry/breaker logic still executes against recorded 429s, timeouts and successes. If replay replaces the whole stack, those policies are untested. Say which side of each policy the seam is on, and hand-make failure fixtures (mid-stream drop, malformed tool JSON) because cassettes only contain what actually happened.

- Make replay structurally incapable of calling upstream. The strongest form is a replayer class implementing the gateway interface with no upstream object at all — no flag to flip, no env var that re-enables spend in CI. Complement it with egress denial in CI runners so any accidental live call fails the build. Record is a separate, explicit mode requiring a cassette name, run locally or in a controlled job, never a fallback.

- Key by canonical request identity, versioned. Hash SHA256 over a canonical form (RFC 8785 JCS as the reference: sorted keys, no insignificant whitespace, defined number serialisation) of everything that affects output: model snapshot id (not a floating alias), system and messages, tool definitions, temperature/top-p/seed/max tokens, response format/schema, stop sequences. Exclude or normalise request ids, timestamps, trace headers and auth. Decide tool order consciously: sorting masks a real ordering change, not sorting false-misses if registration order is nondeterministic — fix registration order instead. Stamp canonicalisation_version and schema_version in the cassette header so a spec change invalidates explicitly. Volatile values embedded in the prompt itself (date, user id, retrieved doc ids) are fixed by injecting clock/ids as test fixtures, never by loosening the matcher.

- Strict miss is the product. An unmatched request in replay raises an error naming the cassette and the request hash (plus first-diff against the nearest recorded request if you can compute it), and the fix is a deliberate re-record plus diff review in the PR. Cache-on-miss — call upstream, store, pass — is rejected for the gate because a changed prompt then passes on a fresh unreviewed answer: it hides exactly the change the suite exists to catch, and reintroduces cost, keys and flakiness into CI. Cache semantics belong in local iteration and eval exploration, behind an explicit command.

- Handle trajectories, not just calls. A multi-step run is a sequence: match step by step, fail on divergence at step n with the expected vs actual request diff, fail when a recorded interaction is never consumed (the agent stopped making a call) and when call count or order changes — per-request hash hits alone can miss trajectory regressions. Decide streaming fidelity per layer: replay assembled messages for logic tests, recorded chunk sequences where the SSE parser itself is under test, always preserving finish reason, usage and tool-call argument fragments.

- Govern the lifecycle and the secrets. Cassettes carry model snapshot, recorded-at, owner and expiry; re-record on snapshot change and on a staleness TTL; bulk re-record without diff review is snapshot-blessing and must be blocked by review tooling. Redact before recording (auth headers, PII in prompts and tool results), scan cassettes in CI like code, prefer JSON/JSONL or safe YAML loading, treat imported cassettes as untrusted input, and remember git history retains a leaked secret after the file is fixed. Pair the PR cassette gate with a scheduled live eval/drift job and quality graders over replayed trajectories — that pairing is what restores the proof replay deliberately gives up.

## Diagram

```text
Live-model tests: flaky, slow, token-burning, red ignored
  -> record through retries+breaker at gateway (named cassette)
  -> replay: gateway with NO upstream, egress denied
  -> canonical SHA256 key, sequence matching, unused = fail
  -> miss = CassetteMissError -> re-record + diff review
  -> pair: nightly live evals (quality) + drift check
```

## Worked example

Hypothetical numbers, labelled as such: 240 agent tests calling the live model take 38 minutes, cost a hypothetical $41 per run and flake 6% of builds. After cassettes: the same suite replays in 90 seconds at $0 with zero flakes over 200 builds; a one-word system-prompt edit produces 31 strict misses, each naming its cassette, and the re-record diff shows two responses changed tool choice — caught in review, not production. A nightly live eval on 60 golden cases separately catches a provider-side behaviour shift that cassettes, by design, could not. Numbers invented; separation of shell-proof from model-proof is the lesson.

## Alternates

- **HTTP-level VCR cassettes (VCR.py/Betamax style).** Right when you cannot change the client code and must intercept below the SDK; loses unless body matching is canonicalised — default matchers ignore the body, so prompt changes would not miss — and header/serialisation noise must be allowlisted.

- **Hand-written fixtures at the HTTP boundary (respx-style).** Right for failure modes that never happened live (chaos, malformed payloads, breaker-open sequences) and when prompt changes are frequent enough that cassette brittleness dominates; loses realism — fixtures encode assumptions and drift from provider shapes unless contract-tested.

## Traps

- Cache-on-miss in CI: the suite self-heals and silently approves prompt changes.

- Keying cassettes by test name or sequence position only, so a new prompt replays the old answer and passes.

- Recording inside the retry/circuit-breaker stack (or replaying above it) so those policies are never exercised.

- Fuzzy/semantic matching to reduce misses — it reintroduces masking with extra steps.

- Committing unredacted cassettes: API keys, PII and tool-result records leak into git history permanently.

## Follow-ups

**1. A prompt edit causes 300 misses. Is the design wrong?**

No — that is the signal working. Make the fix cheap: first-diff in the error, one explicit re-record command per cassette, diff grouped by cause in the PR, and review sampled by risk. If misses are mostly volatile-field noise, fix canonicalisation/fixtures, not the miss policy.

**2. Why not just set temperature 0 and a seed?**

Sampling controls are best-effort, not determinism contracts: serving-stack changes, batching and snapshot retirement still move outputs, and tests still cost tokens and need network/keys. Replay removes the model; seed/temperature only ask it to behave.

**3. The provider retires your model snapshot. Walk through it.**

Cassettes stamped with the old snapshot are invalidated as a class; re-record against the new snapshot in a dedicated change, review diffs by category (tool choice, format, refusal), run live evals before/after, and land snapshot bump + cassettes together so no build mixes them.

**4. How do you test a mid-stream drop if it never happened during recording?**

Hand-made fixtures alongside cassettes: truncated chunk sequence, malformed tool-call JSON, 429-then-success. Cassettes cover observed reality; fixtures cover designed failure modes. Label which is which.

**5. What stops a developer bulk re-recording to make red go green?**

Tooling and review: re-record requires a named cassette and a reason, bulk mode produces a per-cassette diff artefact, CODEOWNERS review on cassette paths, and a metric on re-record churn. Blessing without reading diffs is the snapshot-testing failure transplanted.

**6. Tools are live while the model is replayed. Deterministic?**

No. Tool results, clock, RNG and retrieval state are nondeterministic inputs too. Replay or fixture them at the same seam, inject clock/ids, or explicitly scope the claim to model-shell only and accept the flake source.

## Rubric (/100)

| Criterion | Points |
|---|---:|

| Seam placement and structural no-upstream replay | 20 |

| Canonical identity: field selection, versioning, tool-order and volatile fields | 20 |

| Strict-miss semantics vs cache-on-miss, error design, re-record review | 20 |

| Trajectory/sequence matching, unused interactions, streaming fidelity | 15 |

| Lifecycle: staleness, snapshot invalidation, redaction/secrets | 15 |

| Bounded claim + pairing with live evals/graders | 10 |

## Closing

So the design in one breath: record real responses through the full stack once, replay them from a gateway that has no upstream to call, key everything by a versioned canonical hash, and let a miss fail loudly with the cassette name and hash so prompt changes get reviewed instead of absorbed. That buys a fast, free, deterministic suite for the code around the model — and I would pair it with nightly live evals, because cassette-green proves the shell, never that the model still behaves or that the recorded answer was good. And if I had to name the one decision that carries the whole design, it is the miss policy: strict in the gate, explicit locally, never a silent cache fill — because every other choice, canonicalisation, seam placement, sequence matching, only matters if a change is forced to surface in front of a human instead of being absorbed by the test infrastructure itself.

## Sources

- Practice-style question built from the agent test cassettes sweep: Bernard Tavares seed, 2026-12-28, plus record/replay creator posts (claims author-claimed/unverified). No company attribution. — https://lnkd.in/p/d-EDp_pN

- RFC 8785, JSON Canonicalization Scheme (IETF, June 2020)

- VCR.py on PyPI — https://pypi.org/project/vcrpy/10.0.0/

- Anthropic, Demystifying evals for AI agents (Jan 2026) — https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents

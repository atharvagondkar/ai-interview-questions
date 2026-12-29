---
title: 'Beyond vibe coding: your team ships with coding agents and defect rate is climbing — spec, tests/evals as gates, review discipline, when to write it yourself'
group: AI Engineering
order: 295
---

# Beyond vibe coding: your team ships with coding agents and defect rate is climbing — spec, tests/evals as gates, review discipline, when to write it yourself

> Category: Coding agents / beyond vibe coding · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Attribution note: *Agent Engineer* is Addy Osmani's personal free open-source (Apache-2.0) 19-lesson course on a Google ADK/Vertex stack (addyosmani.com/agents, github.com/addyosmani/agent-engineer, created 2026-03-19). The author is now a Member of Technical Staff at Anthropic working on Claude Code (ex-Google Cloud AI director) — it is **not an Anthropic course**, and ADK is Google's. The FDE / business-value angle in seed posts is the poster's framing, not the course's: the course targets software engineers building and shipping agents and has no customer-discovery, pilot, adoption or value module. Do not confuse it with Osmani's separate *agent-skills* pack (the other "19"). Seed post exact wording is unverified in public search. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Your team adopted coding agents enthusiastically; velocity is up but escaped defects, review burden and 'nobody understands this module' are climbing. Design the disciplined workflow: spec quality, tests/evals as merge gates, review discipline for agent-generated code, context/instruction files, and clear rules for when an engineer writes it themselves. Include metrics that prove discipline is working without killing velocity.

## Angle

agents amplify the engineering system you have: spec, tests and review are the control plane

## Model solution — key points

- Diagnose first: defect taxonomy (spec ambiguity, missing tests, shallow review, context starvation) from escaped-defect review — fix the system, not the vibes.

- Spec as input quality: task briefs with acceptance criteria, non-goals, constraints and examples; small scoped tasks over sprawling prompts; plan-then-implement for anything touching auth/data/money.

- Tests/evals as gates: agent writes tests first or alongside, CI must pass typecheck/lint/unit/integration, coverage on changed lines, mutation/property tests for critical logic; no gate, no merge — regardless of author.

- Review discipline: human owns the diff; review for intent and invariants, not style (automate style); require agent to summarise changes, risks and test evidence; smaller PRs, CODEOWNERS on sensitive paths.

- Context engineering: maintained AGENTS.md/instruction files (build/test commands, architecture, conventions, forbidden patterns), curated examples; stale instructions are defects.

- Write-it-yourself rules: novel algorithms, security-critical code, performance hot paths, and anything you cannot review competently — if you can't explain it, you don't ship it.

- Metrics: escaped defects per release, review cycle time, revert rate, % agent PRs passing gates first time, velocity (lead time) — discipline wins if defects fall while lead time holds.

- Attribution honesty: this is the beyond-vibe-coding discipline associated with Addy Osmani's writing; his Agent Engineer course is personal open-source on Google ADK, not an Anthropic course, despite his current Anthropic role.

## Diagram

```text
Spec -> tests/evals as gates -> coding agent in sandbox
  -> review discipline -> defect-rate metrics -> write-it-yourself triggers
```

## Worked example

Hypothetical worked example: escaped defects traced 60% to missing acceptance criteria; adding spec template + test-first gate cuts escapes by half in a quarter while lead time improves, because review stops re-litigating intent.

## Alternates

- **Agent-first with heavy gates.** Wins for well-tested, modular codebases with strong CI; velocity with control.

- **Human-first, agent as reviewer/researcher.** Wins for novel, security-critical or poorly-tested legacy areas until gates exist.

## Traps

- Merging on green CI when tests are agent-written and weak

- Reviewing style while missing intent/invariant violations

- Giant agent PRs nobody can genuinely review

- Stale AGENTS.md steering every agent wrong

- Measuring lines/PRs instead of defects and lead time

## Follow-ups

**1. Agent produces plausible but wrong code passing weak tests. Defence?**

Stronger oracles: property/mutation tests, golden cases, adversarial review prompt, human invariant check.

**2. Reviewers rubber-stamp agent PRs. Fix?**

Smaller PRs, risk-tiered review, reviewer accountability metrics, rotate ownership of agent-heavy modules.

**3. When do you ban agents from a codebase area?**

Unreviewable complexity, regulated/security core without gates, or repeated escapes — time-boxed with exit criteria.

**4. Instruction files drift from reality. Maintenance?**

Owner + review cadence, CI checks that documented commands pass, update in same PR as convention changes.

**5. Velocity pressure to skip gates before launch?**

Risk-based gate tiers pre-agreed; skipping is a recorded decision with owner and payback date.

**6. Measure whether agents help at all?**

Lead time, defect and revert rates vs baseline cohort; self-reported speed is not evidence.

## Rubric (/100)

| Criterion | Points |
|---|---:|

| Framing & correctness | 25 |

| Depth: primitives/trade-offs | 30 |

| Production/scale & failure modes | 25 |

| Metrics/evals & judgement | 20 |

## Closing

Coding agents amplify whatever engineering system they land in, so I fix the system: specs with acceptance criteria, tests and evals as non-negotiable merge gates, small PRs a human genuinely owns, and maintained instruction files so context is curated, not improvised. Engineers write it themselves when the code is novel, security-critical, or beyond their ability to review — if you cannot explain it, you do not ship it. And I prove it with escaped defects, revert rate and lead time together, because discipline that kills velocity will be routed around, and velocity without discipline is just deferred defects.

## Sources

- Practice-style question built from Hossein Hashemi seed post 2026-12-28 and Addy Osmani's Agent Engineer course (personal open-source, Google ADK stack; author now at Anthropic — not an Anthropic course; FDE/business-value is poster framing), verified in sweep dossier. No company attribution. — https://lnkd.in/p/dBBcBPmF

- Addy Osmani, *Agent Engineer* course (personal open-source, Google ADK stack — not an Anthropic course) — https://addyosmani.com/agents/

- Addy Osmani, agent-engineer repo (Apache-2.0) — https://github.com/addyosmani/agent-engineer

- Addy Osmani (author page: MTS at Anthropic, Claude Code; ex-Google Cloud AI) — https://addyosmani.com/

- Comparator: Microsoft, *AI Agents for Beginners* (18 lessons) — https://github.com/microsoft/ai-agents-for-beginners

- Comparator: Hugging Face, *Context Course* — https://huggingface.co/learn/context-course/unit0/introduction.md

---
title: Internal document-search agent
group: AI Engineering
order: 34
---
# Internal document-search agent

> Category: Agents / RAG · Difficulty: very hard · Company: OpenAI · Status: single report · Sourcename: DEV / LLM Dojo — what OpenAI, Anthropic, Mistral and Meta ask

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design an agent for searching internal documents that respects permissions, cites sources and abstains when it should.

## Solution

### Points

- Identity-aware retrieval: user's ACLs applied at query time in the index; documents the user cannot open never enter context.
- Citations: every claim tied to chunk/doc with link; citation correctness evaluated, not just presence.
- Abstention: confidence/coverage thresholds, 'not found in sources you can access' — careful not to leak existence of restricted docs.
- Freshness: incremental indexing, deletion propagation, version awareness; audit log of queries and sources shown.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is permissions, citations and abstention are the product.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
User identity + ACLs
        |
        v
[Identity-aware retrieval: ACL applied in the index]
   docs user cannot open never enter context
        |
        v
[Cited answer: claim -> chunk/doc link]
        |
   coverage/confidence low?
        v
"Not found in sources you can access"
   (no leaking restricted docs' existence)
Freshness: incremental indexing, deletion propagation
```

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

permissions, citations and abstention are the product

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to permissions, citations and abstention are the product; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Citations: every claim tied to chunk/doc with link; citation correctness evaluated, not just presence. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Abstention: confidence/coverage thresholds, 'not found in sources you can access' — careful not to leak existence of restricted docs. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around permissions, citations and abstention are the product: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on permissions, citations and abstention are the product.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Internal document-search agent”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is permissions, citations and abstention are the product. I would start by identity-aware retrieval: user's ACLs applied at query time in the index; documents the user cannot open never enter context. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

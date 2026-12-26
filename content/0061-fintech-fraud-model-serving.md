---
title: Fintech fraud model serving
group: AI Engineering
order: 61
---
# Fintech fraud model serving

> Category: Fintech / ML systems · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Serve a real-time fraud-scoring model in a payments flow: latency, features, fallback, audit.

## Solution

### Points

- Latency: feature fetch + model <50–100ms p99 inside payment path; precomputed features in low-latency store, streaming updates.
- Fallback: rules-only path on model timeout — never block payments on ML availability; shadow mode for new versions.
- Audit: every decision logged with feature snapshot + model version for dispute/regulatory review.
- Drift: score distribution + approval-rate monitoring, champion/challenger, retraining triggers.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is p99 latency and decision auditability.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Payment -> [Feature fetch: precomputed, low-latency
            store + streaming updates]
                    |
                    v
            [Fraud model: <50-100ms p99]
                    |
         +----------+----------+
         v                     v
   Score -> decision     Timeout -> rules-only
   in payment path       fallback (never block
                         payments on ML)
Every decision logged: feature snapshot + model version
Drift: score/approval monitoring, champion/challenger,
  shadow new versions, retraining triggers
```

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

p99 latency and decision auditability

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Latency: feature fetch + model <50–100ms p99 inside payment path; precomputed features in low-latency store, streaming updates. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to p99 latency and decision auditability; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Fallback: rules-only path on model timeout — never block payments on ML availability; shadow mode for new versions. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Audit: every decision logged with feature snapshot + model version for dispute/regulatory review. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on p99 latency and decision auditability.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Fintech fraud model serving”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is p99 latency and decision auditability. I would start by latency: feature fetch + model <50–100ms p99 inside payment path; precomputed features in low-latency store, streaming updates. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

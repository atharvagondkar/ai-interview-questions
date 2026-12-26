---
title: Duplicate records in warehouse pipeline
group: Forward Deployed Engineering
order: 107
---
# Duplicate records in warehouse pipeline

> Category: Data engineering · Difficulty: medium · Company: — · Status: interviewer-published · Sourcename: Khyati Thakur — LinkedIn FDE interview questions (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Customer warehouse pipeline produces duplicates downstream. Find and fix, and prevent recurrence.

## Solution

### Points

- Trace lineage: source keys, joins multiplying rows, late/duplicate events, retry without idempotency.
- Fix: natural keys + upsert/merge semantics, dedupe window, exactly-once where feasible, backfill plan.
- Prevention: uniqueness tests in pipeline CI, row-count reconciliation per stage, alerting on duplicate rate.
- Communicate impact: affected reports/decisions, corrected numbers, timeline.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is idempotency and keys, not dedupe band-aids.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Duplicates appear downstream in warehouse
                        |
                        v
Trace lineage: source keys, joins multiplying rows,
late/duplicate events, retries without idempotency
                        |
                        v
Fix: natural keys + upsert/merge, dedupe window,
exactly-once where feasible, planned backfill
                        |
                        v
Prevent: uniqueness tests in pipeline CI,
row-count reconciliation per stage, duplicate-rate alert
                        |
                        v
Communicate affected reports + corrected numbers
```

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

idempotency and keys, not dedupe band-aids

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Prevention: uniqueness tests in pipeline CI, row-count reconciliation per stage, alerting on duplicate rate. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around idempotency and keys, not dedupe band-aids: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Trace lineage: source keys, joins multiplying rows, late/duplicate events, retry without idempotency. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to idempotency and keys, not dedupe band-aids; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Fix: natural keys + upsert/merge semantics, dedupe window, exactly-once where feasible, backfill plan. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where idempotency and keys, not dedupe band-aids needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Duplicate records in warehouse pipeline”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is idempotency and keys, not dedupe band-aids. I would start by trace lineage: source keys, joins multiplying rows, late/duplicate events, retry without idempotency. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

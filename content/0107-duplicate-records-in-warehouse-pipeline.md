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

## Deep dive — derivations, edge cases and decision rules

Duplicates are almost never created by "the warehouse"; they are multiplied at joins or replayed by retries, and the arithmetic is unforgiving. If a fact table of $N$ rows joins a dimension where a fraction $f$ of keys appear $k$ times instead of once, output rows become:

$$N_{out} = N\,[\,(1-f) + f k\,] = N\,[\,1 + f(k-1)\,]$$

so a mere 0.7% of duplicated dimension keys with three copies each inflates every downstream sum by 1.4% — small enough to pass eyeball checks, large enough to misstate revenue. The durable fix is to make effects idempotent rather than deliveries exactly-once: at-least-once delivery plus an idempotent sink (natural key + upsert/merge, or a deduplication key stored with the row) yields exactly-once *effects*, which is what reports actually need. Two design choices decide whether this works. First, the key must be a business-stable identifier (order_id + line_id), not a hash of mutable attributes, or a corrected amount becomes a second row instead of an update. Second, the dedupe window must exceed the late-arrival tail: if event lateness is roughly exponential with mean $\mu$, a window $W$ still admits a fraction $e^{-W/\mu}$ of duplicates, so $W = 5\mu$ leaves ~0.7% leakage while $W = 7\mu$ leaves ~0.09% — window length is a quantified trade against storage and merge cost, not a guess.

**Hypothetical sensitivity (illustrative numbers only).** Take 2.4M orders/day averaging ₹2,850. The join defect above adds $2{,}400{,}000 \times 0.014 = 33{,}600$ phantom rows, overstating daily revenue by $33{,}600 \times 2{,}850 \approx ₹9.58$ crore — finance will find this before engineering does. Suppose the customer's materiality threshold is ₹10 lakh/day; solving $2.4\text{M} \times f \times 2 \times 2{,}850 = 10{,}00{,}000$ gives $f \approx 0.0073\%$, meaning even 175 duplicated dimension keys breach materiality, so "rare" is not a defence. If a merge-based dedupe job costs a hypothetical ₹18,000/day in compute and prevents the full overstatement, it breaks even against just 0.19% of one day's error — the real negotiation is backfill scope: restating 90 days at ₹2,40,000 of compute plus re-issuing reports, versus restating only the audited quarter.

Edge cases interviewers probe: "Duplicates only appear after the nightly retry" — the load is append-only without a batch idempotency key; make reruns replace the partition or merge on key. "Source legitimately sends corrections with the same key" — you need versioning (effective timestamp, sequence number) and a stated rule for which version wins, not blanket dedupe. "Two genuinely identical purchases, same amount, same minute" — content-hash dedupe would delete real revenue; keys must come from the source system. "Duplicates in the dimension, not the fact" — enforce uniqueness at dimension build time, because every fact join inherits the fan-out. "How do you prove the fix?" — row-count and sum reconciliation per stage, before/after, on the same input snapshot.

Decision rules: if any join key is not proven unique on the dimension side, block promotion to production tables until a uniqueness test passes. If duplicate rate exceeds 0.01% on a finance-facing table, quarantine the batch and alert rather than publishing. If late arrivals beyond the dedupe window exceed 0.1% of volume, extend the window or move to merge-on-key with no window. If a rerun can change row counts, treat the pipeline as broken even if today's numbers look right. If corrected numbers move a reported KPI by more than the customer's materiality threshold, proactively restate and notify report owners before they discover it. Keep the quarantined duplicates rather than deleting them: they are the evidence trail for the restatement, the training set for the uniqueness tests, and the fastest way to prove to finance exactly which periods were misstated and by how much.

### Sources

- dbt, data tests (unique / not_null): https://docs.getdbt.com/reference/resource-properties/data-tests
- Confluent, Kafka message delivery semantics: https://docs.confluent.io/kafka/design/delivery-semantics.html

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

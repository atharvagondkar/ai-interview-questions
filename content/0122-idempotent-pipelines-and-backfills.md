---
title: Idempotent pipelines and backfills
group: Forward Deployed Engineering
order: 122
---
# Idempotent pipelines and backfills

> Category: Data engineering · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design a customer data pipeline that survives retries, late data and backfills without corrupting downstream AI features.

## Solution

### Points

- Idempotency keys + upserts; event-time vs processing-time; watermarks for late data policy.
- Backfill: replayable raw zone, versioned transforms, shadow tables + atomic swap.
- Quality gates: schema contracts, row-count/duplicate checks, quarantine with alerting.
- Lineage so AI feature owners know which data version produced which answer.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is exactly-once effects via keys and watermarks.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Raw zone (replayable) --> versioned transforms
        |                          |
        v                          v
Idempotency keys + upserts   event-time vs processing-time
watermarks set the late-data policy
        |
        v
Quality gates: schema contracts, row-count/duplicate checks
failures quarantined with alerting
        |
        v
Shadow tables --> atomic swap --> AI features
lineage records which data version produced which answer
```

## Deep dive — derivations, edge cases and decision rules

**Exactly-once is a property of effects, not deliveries.** Networks deliver at-least-once once retries exist, so the pipeline must make re-applying an event harmless. Formally, if $f(s,e)$ is the state transition for event $e$, idempotence demands $f(f(s,e),e)=f(s,e)$ for every reachable state $s$. An upsert keyed by a stable idempotency key $k(e)$ achieves this only if the key identifies the business event, not the delivery attempt — a UUID minted per retry defeats the entire design. Watermarks add the time dimension: with partition progress $p_i$ and allowed lateness $\ell$, the watermark is

$$W = \min_i p_i - \ell$$

and any event with event-time below $W$ is late by policy, routed to a side output or a correction stream rather than silently dropped or silently rewriting history. Dedupe state also has a cost derivation: retaining keys for $D$ days at $N$ events per day and $m$ bytes per key costs $N \cdot D \cdot m$ bytes, and $D$ must exceed the maximum plausible retry-plus-backfill horizon or duplicates resurrect after expiry. Backfills are then just replays through the same $f$, landing in a shadow table whose row counts, checksums and feature distributions are diffed before an atomic swap; downstream AI features record the snapshot id so any answer can be traced to the data version that produced it.

**Hypothetical sensitivity (invented numbers).** Suppose 2.4 million events per day, a measured duplicate rate of 0.8% under retry storms, and each corrupted feature row costing ₹35 in downstream rework, refunds or manual review. Expected daily damage without dedupe is $2{,}400{,}000 \times 0.008 \times 35 = ₹672{,}000$. Suppose the dedupe store plus shadow-table backfill machinery costs ₹9,000 per day all-in. Break-even duplicate rate is $9{,}000/(2{,}400{,}000\times35) \approx 0.011\%$ — roughly one duplicate in 9,300 events. Sensitivity: even if corruption cost is only ₹2 per row, break-even is $9{,}000/4{,}800{,}000 \approx 0.19\%$, still below the observed 0.8%, so the machinery pays. It stops paying only when duplicates are rarer than about 0.01% *and* cheap, which is exactly the measurement to demand before descoping.

**Probes interviewers add.** "Same key, different payload — now what?" Answer: store a payload hash beside the key; a hash mismatch is a producer bug or key reuse, so quarantine and alert rather than last-write-wins. "A correction arrives three weeks late, past the watermark?" Answer: it enters the correction stream, restates affected partitions, and feature owners get a version bump — lateness policy governs automation, not truth. "Backfill overwrites a human's manual fix?" Answer: manual corrections live in an overlay table merged after replay, so replay can never clobber them. "A deletion request must erase a customer from features already computed?" Answer: tombstone events propagate through the same pipeline, shadow rebuild excludes the subject, and lineage proves which snapshots were restated.

Feature-store consumers need the same discipline on the read side: point-in-time correctness means a training example may only join feature values whose event-time and ingestion-time both precede the label time, otherwise backfilled corrections leak future information into training and offline metrics flatter a model that will disappoint online. Versioned snapshots make this join reproducible, and the lineage record should name the snapshot, transform version and watermark policy together, because any one alone cannot recreate the feature row an auditor is asking about.

**Decision rules.** If the dedupe retention $D$ is shorter than the longest backfill horizon, then extend retention or accept and document duplicate resurrection. If late events exceed 0.5% of daily volume, then revisit $\ell$ and producer clocks before blaming consumers. If a shadow-table diff moves any headline feature mean by more than 2%, then block the swap pending owner sign-off. If schema contracts fail on more than 0.1% of rows, then quarantine the batch and page the producer; never coerce silently into AI features.

### Sources

- [Apache Kafka documentation — delivery semantics](https://kafka.apache.org/documentation/#semantics)
- [Apache Iceberg documentation](https://iceberg.apache.org/docs/latest/)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

exactly-once effects via keys and watermarks

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around exactly-once effects via keys and watermarks: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Idempotency keys + upserts; event-time vs processing-time; watermarks for late data policy. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to exactly-once effects via keys and watermarks; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Backfill: replayable raw zone, versioned transforms, shadow tables + atomic swap. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where exactly-once effects via keys and watermarks needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Idempotent pipelines and backfills”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is exactly-once effects via keys and watermarks. I would start by idempotency keys + upserts; event-time vs processing-time; watermarks for late data policy. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

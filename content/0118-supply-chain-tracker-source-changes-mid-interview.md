---
title: Supply-chain tracker, source changes mid-interview
group: Forward Deployed Engineering
order: 118
---
# Supply-chain tracker, source changes mid-interview

> Category: Decomposition · Difficulty: medium · Company: Palantir · Status: single report · Sourcename: TechPrep — Palantir decomposition round guide

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design a supply-chain tracker — then the data source changes from live API to daily batch file. Adapt.

## Solution

### Points

- Entities: shipment, leg, location events, ETA; users: ops, customers, exception handlers.
- API design: ingest abstraction so source swap changes adapter, not core; idempotent event ingestion.
- Batch reality: freshness labels in UI, ETA uncertainty widened, exception detection on stale data.
- Reconcile: late/duplicate/out-of-order events, backfill, audit trail.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is design for source volatility.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Live API ----+                    Daily batch file ----+
             v                                          v
        Source adapter (swap changes adapter, not core)
                        |
                        v
Idempotent event ingestion: shipment | leg | location | ETA
late/duplicate/out-of-order events reconciled; backfill
                        |
                        v
Tracker core --> ops view | customer view | exceptions
                        |
                        v
Batch reality in UI: freshness labels, wider ETA uncertainty,
exception detection on stale data
```

## Deep dive — derivations, edge cases and decision rules

The source swap is really a change in the information process, and the design must make that visible rather than pretending the tracker is unchanged. Separate three clocks for every shipment: event time when something physically happened, ingestion time when you learned it, and display time when a user acts. A live API keeps ingestion lag near minutes; a daily batch makes data age $A$ roughly uniform between the batch cut-off and 24 hours later, so expected staleness is about 12 hours plus processing delay. ETA uncertainty must widen accordingly. If transit-time variance is $\sigma_{\text{transit}}^2$ and staleness adds independent variance $\sigma_{\text{stale}}^2$, then:

$$\sigma_{\text{ETA}}^2=\sigma_{\text{transit}}^2+\sigma_{\text{stale}}^2,\qquad E[A]\approx\frac{\Delta_{\text{batch}}}{2}+T_{\text{process}}$$

Showing a point ETA computed from day-old positions without that widened interval is a correctness bug, not a cosmetic issue. The adapter pattern protects the core: both sources emit the same canonical events — shipment, leg, location, status, event time, source sequence — into an idempotent store keyed by a deterministic event identity. Replaying a batch file, receiving duplicates, or backfilling a missed day must converge to the same state. Order events by event time with source sequence as tie-breaker, keep superseded records for audit, and never let a late-arriving older event overwrite a newer status without a reconciliation rule.

Exception detection also changes character. With live data you alert on movement anomalies; with batch data you alert on absence — a shipment that should have produced a scan in yesterday's file but did not — and every alert must carry its data-as-of timestamp.

**Second worked example (hypothetical).** Imagine, hypothetically, 38,000 active shipments and a batch arriving at 02:00 covering the prior day. Average staleness at the 10:00 operations review is about 20 hours for events just after cut-off, versus 15 minutes under the old API. Suppose each stale-driven false exception costs 6 minutes of operator time and the batch creates 900 false exceptions daily, costing $900\times6/60=90$ operator-hours. Adding freshness labels, absence-based rules, and widened ETA bands costs 5 engineer-weeks hypothetically and cuts false exceptions by 70%, saving 63 hours daily. Break-even against a loaded operator cost of ₹600 per hour: daily saving is $63\times600=₹37{,}800$, so a ₹6,00,000 build pays back in about $600{,}000/37{,}800\approx15.9$ days. Sensitivity: if false exceptions are only 200 daily, payback stretches beyond 70 days and a cheaper labelling-only fix wins.

**Edge cases and probes.** If the batch file silently drops a carrier, row-count and checksum reconciliation against a manifest must fail loudly before users trust the board. Time zones and daylight-saving transitions corrupt naive timestamps; store UTC with the source's local offset preserved. A shipment splitting into multiple legs, or merging into a consolidated load, breaks one-row-per-shipment models — model legs and parent-child relationships from the start. Interviewers may ask how customers see the change: freshness badges, “last updated” per shipment, and ETA ranges instead of false minute-level promises. If the API returns later, the same canonical events let you run both sources and reconcile discrepancies during cutover.

**Decision rules.** If data age exceeds the decision window for an exception type, then suppress that alert or relabel it as a data-quality alert. If duplicate or out-of-order events exceed 1% of a batch, then quarantine the file and notify the provider before publishing. If ETA interval width exceeds the customer's planning tolerance, then show the range and the reason, never a single time. If a source cannot supply event time distinct from file time, then treat all its statuses as lower confidence in ranking and display. If backfill changes a status a customer already acted on, then emit a correction event with an audit trail rather than silently rewriting history.

### Sources

- [GS1 — EPCIS and CBV standards](https://www.gs1.org/standards/epcis)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

design for source volatility

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to design for source volatility; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: API design: ingest abstraction so source swap changes adapter, not core; idempotent event ingestion. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Batch reality: freshness labels in UI, ETA uncertainty widened, exception detection on stale data. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around design for source volatility: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where design for source volatility needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Supply-chain tracker, source changes mid-interview”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is design for source volatility. I would start by entities: shipment, leg, location events, ETA; users: ops, customers, exception handlers. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

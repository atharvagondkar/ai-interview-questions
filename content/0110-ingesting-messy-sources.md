---
title: Ingesting messy sources
group: Forward Deployed Engineering
order: 110
---
# Ingesting messy sources

> Category: Data engineering · Difficulty: hard · Company: — · Status: interviewer-published · Sourcename: Khyati Thakur — LinkedIn FDE interview questions (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Customer data lives in PDFs, spreadsheets, a legacy DB and email. Design ingestion for an AI product.

## Solution

### Points

- Inventory + prioritise by value/effort; start with the two sources covering 80% of questions.
- Pipelines: extraction (OCR/tables), normalisation, dedupe, metadata/ACL capture, provenance per chunk.
- Incremental sync + deletion propagation; data quality dashboards; quarantine bad records, don't silently drop.
- Eval retrieval per source; messy-source failure slices drive cleanup priorities.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is connectors, normalisation, provenance, incremental sync.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
PDFs -----+  Spreadsheets --+  Legacy DB --+  Email --+
          |                 |              |          |
          v                 v              v          v
   Extraction (OCR/tables) + normalisation + dedupe
   metadata/ACL capture + provenance per chunk
                        |
                        v
Incremental sync + deletion propagation
data-quality dashboard; bad records quarantined, not dropped
                        |
                        v
Start with 2 sources covering ~80% of questions
eval retrieval per source; failure slices set cleanup order
```

## Deep dive — derivations, edge cases and decision rules

Ingestion quality multiplies, it does not average. If extraction, normalisation, deduplication, and permission-tagging each preserve a fraction of records correctly, the usable fraction of the corpus is their product:

$$Y = y_{extract} \times y_{normalise} \times y_{dedupe} \times y_{acl}$$

Four stages at a respectable 95% each yield $0.95^4 \approx 81\%$ usable data, and retrieval recall can never exceed that ceiling no matter how good the embedding model is — which is why ingestion deserves the same eval rigour as generation. Each source type fails in its own dialect: PDFs lose table structure and reading order, spreadsheets hide meaning in merged cells, colour, and the second tab nobody mentions, legacy databases encode business rules in status codes and nulls, and email duplicates the same thread with diverging attachments. The architecture that survives this is boring on purpose: land raw bytes immutably with provenance (source, owner, timestamp, ACL) before any parsing, parse into a common chunk schema that carries that provenance through, quarantine failures with reasons instead of dropping them, and sync incrementally with deletion propagation — a deleted or re-permissioned document that remains retrievable is a security incident, not a data-quality footnote. Entity resolution across sources (is this spreadsheet row the same customer as that DB record?) should be precision-first: a false merge leaks one customer's data into another's answer, while a false split merely duplicates a chunk.

**Hypothetical sensitivity (illustrative numbers only).** Suppose 180,000 PDFs totalling 900,000 pages, where premium OCR costs a hypothetical ₹2.10/page more than the basic extractor — ₹18.9 lakh extra — but lifts extraction yield from 88% to 96%. With downstream yields of 0.96, 0.98, and 0.99, overall usable corpus rises from $0.88 \times 0.932 \approx 82.0\%$ to $0.96 \times 0.932 \approx 89.5\%$, recovering ~13,500 documents. If each recovered document avoids a manual fix costing ₹450 in analyst time, value is ~₹60.8 lakh against ₹18.9 lakh cost. Break-even: the premium pays if it recovers at least $18{,}90{,}000/450 = 4{,}200$ documents, i.e. a yield lift of only ~2.5 points instead of 8 — so even a pessimistic OCR improvement clears the bar, whereas spending the same money on a better embedding model cannot raise recall above the 82% ceiling at all. Sensitivity flips for born-digital PDFs, where basic extraction already yields 98% and the premium buys almost nothing; route by document type, not by blanket policy.

Edge cases interviewers probe: "Spreadsheets are the real system of record" — version chaos means you need file-level lineage and a named owner per workbook, or answers cite last quarter's numbers. "Email contains the approvals" — thread reconstruction and attachment-to-message binding matter more than OCR quality. "Permissions differ per folder and change monthly" — capture ACLs at chunk level and re-sync them on the same cadence as content; test with a revoked-access account. "Legacy DB has no change feed" — snapshot diffing on hashes works, but budget for full-table scans and negotiate a read replica. "Customer wants everything ingested before launch" — show the yield product and question-coverage curve; two sources answering 80% of questions beat five sources at 60% yield each.

Decision rules: if a source's end-to-end yield is under 85%, fix extraction before tuning retrieval on top of it. If deletion or ACL changes cannot propagate within the customer's security window (say 24 hours), do not ingest that source into a shared index. If quarantine exceeds 5% of a source's records, pause and fix the parser rather than letting silent gaps bias answers. If a source answers under 5% of sampled questions but costs over 20% of ingestion effort, defer it past launch. If provenance cannot be attached to every chunk, the chunk does not enter the index — un-citable content is a liability in an enterprise answer.

### Sources

- Unstructured, documentation: https://docs.unstructured.io/
- Apache Tika, project documentation: https://tika.apache.org/

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

connectors, normalisation, provenance, incremental sync

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Inventory + prioritise by value/effort; start with the two sources covering 80% of questions. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to connectors, normalisation, provenance, incremental sync; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Pipelines: extraction (OCR/tables), normalisation, dedupe, metadata/ACL capture, provenance per chunk. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Incremental sync + deletion propagation; data quality dashboards; quarantine bad records, don't silently drop. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where connectors, normalisation, provenance, incremental sync needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Ingesting messy sources”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is connectors, normalisation, provenance, incremental sync. I would start by inventory + prioritise by value/effort; start with the two sources covering 80% of questions. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

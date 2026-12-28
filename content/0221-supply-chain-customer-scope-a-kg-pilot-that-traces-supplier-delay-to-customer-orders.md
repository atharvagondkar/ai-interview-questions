---
title: 'Supply-chain customer: scope a KG pilot that traces supplier delay to customer orders'
group: Forward Deployed Engineering
order: 221
---
# Supply-chain customer: scope a KG pilot that traces supplier delay to customer orders

> Category: KG deployment / supply chain · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A manufacturer has ERP/WMS/TMS/planning data but cannot answer which customer orders a supplier delay hits. As FDE, scope ontology, graph population, planner workflow and pilot success criteria.

## Angle

Multi-system ontology, disruption tracing, planner-in-the-loop. Strong answers design for the customer's real systems: permission boundaries, failure injection, verification after write, and a rollback the customer's operators can actually run. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Discovery: planners' real questions, decisions and deadlines; systems of record per entity (supplier, component, PO, inventory, plant, shipment, order), owners, freshness, ID quality/master-data inconsistency.
- Ontology v1 narrow: Supplier-Component-PO-Inventory-Plant-Shipment-Order with typed edges, validity time, provenance per edge; shared vocabulary signed off by planners, not just IT.
- Population: deterministic joins on canonical IDs first, entity resolution for supplier/component variants with human review thresholds, LLM extraction only for unstructured docs with validation.
- Traversal product: delay event → affected components/POs/plants/orders ranked by revenue/date/penalty, with traversed path as evidence; what-if alternate supplier/expedite options.
- Planner workflow: recommendation queue, approve/edit/reject, write-back to planning system only via approved actions, audit trail; no autonomous reordering in pilot.
- Pilot proof: replay 10 historical disruptions, measure recall of affected orders vs planner manual list, time-to-impact-answer, false-alarm rate; baseline spreadsheet/SQL process timed.
- Handover: ontology owner, data-quality monitors, edge staleness alerts, expansion criteria to second plant/commodity.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: KG deployment / supply chain
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: replay March disruption — manual tracing took planners 2 days and found 31 orders; pilot graph answers in 4 minutes, finds 34 (3 missed manually, verified), 2 false positives from stale PO status. Success bar: ≥95% affected-order recall, <10% false positives, answer <15 min. Stale-edge freshness SLA becomes a launch gate, not a footnote.

The quantitative spine to state out loud is:

$$\text{traversal cost}\approx\sum_{h=1}^{H}\prod_{i=1}^{h}\text{branching}_i\qquad\text{vs}\qquad\text{join cost}\approx H\times\text{scan/index probes}$$

Graph traversal wins when relationship hops dominate and branching is bounded; it loses when the question is aggregation over many rows, where columnar SQL is built for exactly that scan. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Warehouse SQL + recursive joins', 'when': 'If IDs are clean and depth ≤2-3 — cheaper pilot, migrate only if traversal patterns outgrow it.'}
- {'title': 'Full enterprise ontology first', 'when': 'Only with executive mandate and funded governance; otherwise pilot dies in modelling.'}

## Traps

- Modelling everything before one decision works.
- LLM-extracted edges without provenance/validation driving planner actions.
- No historical replay — demo on clean data only.
- Autonomous write-back before trust is earned.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on multi-system ontology, disruption tracing, planner-in-the-loop. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Discovery: planners' real questions, decisions and deadlines; systems of record per entity (supplier, component, PO, inventory, plant, shipment, order), owners, freshness, ID quality/master-data inconsistency.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Ontology v1 narrow: Supplier-Component-PO-Inventory-Plant-Shipment-Order with typed edges, validity time, provenance per edge; shared vocabulary signed off by planners, not just IT. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Pilot proof: replay 10 historical disruptions, measure recall of affected orders vs planner manual list, time-to-impact-answer, false-alarm rate; baseline spreadsheet/SQL process timed.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Population: deterministic joins on canonical IDs first, entity resolution for supplier/component variants with human review thresholds, LLM extraction only for unstructured docs with validation. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Traversal product: delay event → affected components/POs/plants/orders ranked by revenue/date/penalty, with traversed path as evidence; what-if alternate supplier/expedite options.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around multi-system ontology, disruption tracing, planner-in-the-loop: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Scope one disruption decision, prove it on historical replays with planner-verified recall, and keep humans approving every operational action.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Tauseef Irfan — supply-chain ontology post (practice-style, study-derived) — https://www.linkedin.com/posts/tauseefirfan_supplychain-knowledgegraph-ontology-activity-7528182197795721216-d5Fh

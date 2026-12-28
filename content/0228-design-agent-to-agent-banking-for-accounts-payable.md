---
title: 'Design agent-to-agent banking for accounts payable'
group: System Design
order: 228
---
# Design agent-to-agent banking for accounts payable

> Category: A2A / fintech system design · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design AP automation: AP agent, bank liquidity agent, routing agent, fraud/compliance agents. Separate A2A coordination, MCP tool access, mandate authorisation and payment rail; include limits, evidence, partial failure.

## Angle

Who works / which tools / authorised to spend / how money moves — four separate layers. Strong answers bound consistency, latency and cost explicitly, state what fails closed versus degrades, and reconcile state after partial failure at ten times the volume. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Layers: A2A = who does work (delegation, task lifecycle); MCP/controlled APIs = tools/systems access; mandate/AP2-style authorisation = who approved spend, limits; rail (ACH/RTP/FedNow/SWIFT/cards) = money movement. None substitutes another.
- Flow: invoice intake/OCR → AP agent matches PO/GRN/invoice (3-way) via MCP ERP tools → fraud/compliance checks (vendor bank-change, duplicate, sanctions) → liquidity agent checks balance/forecast → routing agent picks cheapest valid rail by amount/urgency/cutoff → approval per mandate → payment execution idempotent → reconciliation.
- Identity/policy: scoped credentials per agent, vendor-master change = high-risk approval + callback verification, amount limits, dual approval thresholds, aggregate-intent/structuring detection.
- State/partial failure: task state vs payment state separate; rail timeout ≠ failure — query status by idempotency key; compensation/reversal workflows; cancelling A2A task does not reverse settled payment.
- Evidence: mandate, invoice/PO hashes, checks passed, approver, rail reference, ledger entries — auditor-replayable per payment.
- Scale/ops: payment calendar/cutoffs, queueing by value date, rate limits per bank API, fallback rail, observability per stage, kill switch per agent/vendor.
- Human accountability: named owner per agent, exception queue UX, SLA for compliance holds.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: A2A / fintech system design
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: ₹8.4L invoice, PO matched, vendor bank account changed 2 days ago → compliance hold + callback to known number, payment blocked despite AP agent confidence. Liquidity agent reports balance sufficient but forecast dips below buffer if paid today via RTP; routing picks ACH next-day within terms. Approval mandate: AP manager ≤₹10L with dual control >₹5L — two approvals recorded before rail submission with idempotency key ap:inv_7731.

The quantitative spine to state out loud is:

$$\text{effective authority}=\text{grant}\cap\text{scope}\cap\text{validity window}\cap\text{not-revoked}$$

Authority is an intersection, re-evaluated at use time: a grant that has expired, exceeded scope, or been revoked authorises nothing, however convincing the original approval looked. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Architecture

AP agent →(A2A) compliance/liquidity/routing agents; each →(MCP) ERP/bank/compliance tools; mandate service gates execution; payment service → rails; ledger/reconciliation + evidence store + exception queue.

## Scaling

Scale stateless tier horizontally; partition by tenant/key with hot-partition mitigation; cache hot reads with ACL-aware keys; queue/backpressure async work; multi-AZ failover with stated RTO/RPO; load-test traversal/routing p95/p99 and cost per request before launch.

## Deployment — AWS / GCP / Azure

['AWS: API Gateway/ALB, ECS/EKS or Lambda, RDS/Aurora or DynamoDB as data model dictates, ElastiCache, SQS/EventBridge, KMS, CloudWatch/X-Ray.', 'GCP: Cloud Load Balancing/API Gateway, Cloud Run/GKE, Cloud SQL/Spanner or Firestore, Memorystore, Pub/Sub, Cloud KMS, Cloud Monitoring/Trace.', 'Azure: API Management/Front Door, Container Apps/AKS, Azure SQL/Cosmos DB, Azure Cache for Redis, Service Bus/Event Grid, Key Vault, Azure Monitor.', 'All clouds: IaC, staged canary + rollback, secrets in KMS/Key Vault, audit logs exported to customer SIEM, cost alerts by tenant/feature.']

## Alternates

- {'title': 'Single agent + banking APIs', 'when': 'One company, low volume, no cross-org delegation — A2A overhead unjustified.'}
- {'title': 'Deterministic AP workflow, LLM only extraction', 'when': 'High-volume predictable invoices; agents for exceptions only.'}

## Traps

- Conflating authorisation with settlement.
- Peer agent claim as payment proof.
- Vendor bank-change without out-of-band verification.
- No idempotency/status-query on rail timeout.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on who works / which tools / authorised to spend / how money moves — four separate layers. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Layers: A2A = who does work (delegation, task lifecycle); MCP/controlled APIs = tools/systems access; mandate/AP2-style authorisation = who approved spend, limits; rail (ACH/RTP/FedNow/SWIFT/cards) = money movement. None substitutes another.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Flow: invoice intake/OCR → AP agent matches PO/GRN/invoice (3-way) via MCP ERP tools → fraud/compliance checks (vendor bank-change, duplicate, sanctions) → liquidity agent checks balance/forecast → routing agent picks cheapest valid rail by amount/urgency/cutoff → approval per mandate → payment execution idempotent → reconciliation. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Scale/ops: payment calendar/cutoffs, queueing by value date, rate limits per bank API, fallback rail, observability per stage, kill switch per agent/vendor.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Identity/policy: scoped credentials per agent, vendor-master change = high-risk approval + callback verification, amount limits, dual approval thresholds, aggregate-intent/structuring detection. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. State/partial failure: task state vs payment state separate; rail timeout ≠ failure — query status by idempotency key; compensation/reversal workflows; cancelling A2A task does not reverse settled payment.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around who works / which tools / authorised to spend / how money moves — four separate layers: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Keep coordination, tools, authorisation and rail as four auditable layers, and design partial failure around money state — not task state.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Vivek Viswanathan — agent-to-agent banking Pulse (practice-style) — https://www.linkedin.com/pulse/agent-to-agent-banking-how-a2a-reshape-banks-vivek-viswanathan-for8f

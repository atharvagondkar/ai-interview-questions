---
title: 'Design budget enforcement that fails closed under concurrency'
group: System Design
order: 238
---
# Design budget enforcement that fails closed under concurrency

> Category: LLM gateway / FinOps · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Many agents share one task/tenant budget; completion tokens are unknown at admission. Design reservation/settlement, hierarchical budgets, chargeback reconciliation and overspend bounds.

## Angle

Reserve-then-settle; TPM/budget checks structurally approximate. Strong answers bound consistency, latency and cost explicitly, state what fails closed versus degrades, and reconcile state after partial failure at ten times the volume. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Admission: estimate input tokens exactly, reserve output capacity (max_tokens or predicted p95) atomically against hierarchical budgets org→unit→app→agent→user/task; reject/queue/degrade when reservation fails.
- Settlement: reconcile actual usage after completion, release unused reservation, charge retries/tools/sub-agents to same task budget; ledger tagged tenant/feature/task.
- Concurrency bound: in-flight reservations cap overspend; state approximation honestly — exact pre-execution cost impossible because output/reasoning unknown.
- State design: Postgres for keys/budgets/spend log, Redis for counters/cooldown/cache; atomic Lua/transaction for reserve, logging off latency path, idempotent settlement on retry.
- Enforcement UX: 429 with retry-after/budget reason, auto-degrade to cheaper model/batch where policy allows, kill switch for runaway loops (step/retry/delegation caps).
- Reconciliation: gateway estimate vs provider invoice daily, tolerance alerts, shared platform cost allocation, chargeback reports teams trust.
- Failure: budget store down → fail closed for writes/high-cost, cached policy with bounded stale window for reads; audit gaps marked.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: LLM gateway / FinOps
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: task budget ₹1,000, 20 sub-agents concurrently request calls estimated ₹80 each. Reservation admits 12 (₹960 reserved), queues/degrades 8 instead of all 20 spending then discovering ₹1,600. Actuals settle at ₹55 avg, releasing ₹25×12 for queued work. Overspend bound = reservation estimation error, stated and monitored, not 'exact cost before handshake'.

The quantitative spine to state out loud is:

$$\text{overspend bound}\le\sum_{\text{in-flight}}(\text{reserved}-\text{actual})^{+}\quad\text{with fail-closed admission}$$

Because output tokens are unknown at admission, enforcement is reservation plus settlement; the design goal is a bounded, auditable overspend window, not exact pre-pricing. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Architecture

Apps/agents → gateway (auth, reserve, route, settle) → providers; Postgres ledger/budgets, Redis counters; telemetry → chargeback/reconciliation; policy control plane.

## Scaling

Scale stateless tier horizontally; partition by tenant/key with hot-partition mitigation; cache hot reads with ACL-aware keys; queue/backpressure async work; multi-AZ failover with stated RTO/RPO; load-test traversal/routing p95/p99 and cost per request before launch.

## Deployment — AWS / GCP / Azure

['AWS: API Gateway/ALB, ECS/EKS or Lambda, RDS/Aurora or DynamoDB as data model dictates, ElastiCache, SQS/EventBridge, KMS, CloudWatch/X-Ray.', 'GCP: Cloud Load Balancing/API Gateway, Cloud Run/GKE, Cloud SQL/Spanner or Firestore, Memorystore, Pub/Sub, Cloud KMS, Cloud Monitoring/Trace.', 'Azure: API Management/Front Door, Container Apps/AKS, Azure SQL/Cosmos DB, Azure Cache for Redis, Service Bus/Event Grid, Key Vault, Azure Monitor.', 'All clouds: IaC, staged canary + rollback, secrets in KMS/Key Vault, audit logs exported to customer SIEM, cost alerts by tenant/feature.']

## Alternates

- {'title': 'Post-hoc alerts only', 'when': 'Low spend/trusted internal use; runaway loop burns budget before alert.'}
- {'title': 'Per-call caps only', 'when': 'Simpler; shared task budget still overspent by fan-out.'}

## Traps

- Claiming exact pre-execution cost.
- Budget check reading stale total with no reservation.
- Sub-agent spend untagged to parent task.
- Fail-open budget store for high-cost calls.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on reserve-then-settle; TPM/budget checks structurally approximate. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Admission: estimate input tokens exactly, reserve output capacity (max_tokens or predicted p95) atomically against hierarchical budgets org→unit→app→agent→user/task; reject/queue/degrade when reservation fails.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Settlement: reconcile actual usage after completion, release unused reservation, charge retries/tools/sub-agents to same task budget; ledger tagged tenant/feature/task. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Reconciliation: gateway estimate vs provider invoice daily, tolerance alerts, shared platform cost allocation, chargeback reports teams trust.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Concurrency bound: in-flight reservations cap overspend; state approximation honestly — exact pre-execution cost impossible because output/reasoning unknown. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. State design: Postgres for keys/budgets/spend log, Redis for counters/cooldown/cache; atomic Lua/transaction for reserve, logging off latency path, idempotent settlement on retry.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around reserve-then-settle; TPM/budget checks structurally approximate: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Reserve atomically, settle actuals, bound the overspend window, and reconcile to invoice — approximate admission with hard caps beats exact-sounding fiction.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Suresh Rajashekaraiah token governance; Yatin T. gateway internals (practice-style) — https://www.linkedin.com/posts/suresh-rajashekaraiah_enterprisearchitecture-agenticai-aigovernance-activity-7531616999995674624-9ecC

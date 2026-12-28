---
title: 'Design a multi-tenant self-improving agent platform'
group: System Design
order: 235
---
# Design a multi-tenant self-improving agent platform

> Category: Harness platform / system design · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design a platform where each tenant's agent harness improves from its tasks: per-tenant libraries, isolation, provenance/audit of every harness version on every trace, budget caps and rollback.

## Angle

Tenant isolation, version provenance, probe fan-out budgeting. Strong answers bound consistency, latency and cost explicitly, state what fails closed versus degrades, and reconcile state after partial failure at ten times the volume. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Isolation: per-tenant improvement library, memory, skills, credentials; no cross-tenant lesson sharing by default; opt-in anonymised sharing with review.
- Versioning: harness as deployable unit (prompt+tools+skills+memory snapshot+model), content-addressed, every trace records harness version + probe lineage.
- Probe scheduling: fan-out queue with per-task/tenant budget caps (tokens, money, wall-clock), early stopping, priority by task value, graceful degradation to base harness when budget exhausted.
- Sandboxing: executor isolation, network egress policy, secret scoping, rubric/answer leakage prevention, spend tracking per probe.
- Promotion/rollback: held-out gate per tenant, canary cohort, instant rollback to prior/base harness, audit of who/what approved promotion (system vs human).
- Drift/continual learning: reset-to-base + library retrieval vs inheriting tailored harness; transfer across domains with failure monitoring; stale lesson expiry.
- Scale/cost: probe cost dominates — cache probe results by task/harness hash, batch offline improvement for non-urgent tasks, capacity planning by k and task mix.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Harness platform / system design
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: tenant A hard-task tier budget ₹500/task allows k=5 probes; tenant B routine tier k=1. Probe queue saturates → routine tasks degrade to base harness with user-visible quality/cost note, hard tasks keep budget. A poisoned lesson in tenant A library is revoked by ID; traces show exactly which tasks used harness vA-118, rollback to vA-117 in one operation, tenant B unaffected.

The quantitative spine to state out loud is:

$$\text{overspend bound}\le\sum_{\text{in-flight}}(\text{reserved}-\text{actual})^{+}\quad\text{with fail-closed admission}$$

Because output tokens are unknown at admission, enforcement is reservation plus settlement; the design goal is a bounded, auditable overspend window, not exact pre-pricing. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Architecture

Tenants → agent runtime (base+adopted harness) → probe scheduler/sandboxes → promotion gate → per-tenant library/version store; trace/audit store; budget/FinOps control plane.

## Scaling

Scale stateless tier horizontally; partition by tenant/key with hot-partition mitigation; cache hot reads with ACL-aware keys; queue/backpressure async work; multi-AZ failover with stated RTO/RPO; load-test traversal/routing p95/p99 and cost per request before launch.

## Deployment — AWS / GCP / Azure

['AWS: API Gateway/ALB, ECS/EKS or Lambda, RDS/Aurora or DynamoDB as data model dictates, ElastiCache, SQS/EventBridge, KMS, CloudWatch/X-Ray.', 'GCP: Cloud Load Balancing/API Gateway, Cloud Run/GKE, Cloud SQL/Spanner or Firestore, Memorystore, Pub/Sub, Cloud KMS, Cloud Monitoring/Trace.', 'Azure: API Management/Front Door, Container Apps/AKS, Azure SQL/Cosmos DB, Azure Cache for Redis, Service Bus/Event Grid, Key Vault, Azure Monitor.', 'All clouds: IaC, staged canary + rollback, secrets in KMS/Key Vault, audit logs exported to customer SIEM, cost alerts by tenant/feature.']

## Alternates

- {'title': 'Single-tenant self-hosted harness', 'when': 'Regulated customers requiring full isolation/control.'}
- {'title': 'Offline central improvement', 'when': 'Vendor improves base harness from aggregated evals; tenants get versioned releases, no per-tenant recursion.'}

## Traps

- Cross-tenant lesson leakage by default.
- Traces without harness version — incidents unreproducible.
- Unbounded probe fan-out cost.
- Rollback that cannot identify affected tasks.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on tenant isolation, version provenance, probe fan-out budgeting. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Isolation: per-tenant improvement library, memory, skills, credentials; no cross-tenant lesson sharing by default; opt-in anonymised sharing with review.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Versioning: harness as deployable unit (prompt+tools+skills+memory snapshot+model), content-addressed, every trace records harness version + probe lineage. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Drift/continual learning: reset-to-base + library retrieval vs inheriting tailored harness; transfer across domains with failure monitoring; stale lesson expiry.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Probe scheduling: fan-out queue with per-task/tenant budget caps (tokens, money, wall-clock), early stopping, priority by task value, graceful degradation to base harness when budget exhausted. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Sandboxing: executor isolation, network egress policy, secret scoping, rubric/answer leakage prevention, spend tracking per probe.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around tenant isolation, version provenance, probe fan-out budgeting: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Isolate libraries per tenant, version every harness on every trace, cap probe budgets with graceful degradation, and make rollback a one-operation, auditable event.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Sumanth P Harness² seed (practice-style, study-derived) — https://lnkd.in/p/dhwGVMz4

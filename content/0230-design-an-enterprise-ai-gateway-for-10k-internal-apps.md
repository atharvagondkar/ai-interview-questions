---
title: 'Design an enterprise AI gateway for 10k internal apps'
group: System Design
order: 230
---
# Design an enterprise AI gateway for 10k internal apps

> Category: AI gateway / platform · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design an AI gateway: control vs data plane, compliance-first model routing, token budgets/chargeback, regional enforcement during control-plane outage, gateway latency budget. Distinguish AI gateway from agent gateway.

## Angle

Compliance-first routing, control/data plane, budgets that fail closed. Strong answers bound consistency, latency and cost explicitly, state what fails closed versus degrades, and reconcile state after partial failure at ten times the volume. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Planes: control plane (registry, policy, budgets, model catalogue, keys) vs data plane (regional gateways enforcing cached policy, routing, metering); feedback plane (usage/quality/cost telemetry).
- Routing: filter eligible models by residency/security/data classification/capability first, then optimise cost/latency/quality; fallback must remain compliant — no silent downgrade to non-compliant model.
- Identity/budgets: virtual keys per app/team, hierarchical budgets org→unit→app→agent→user, reservation+settlement under concurrency, rate limits RPM/TPM with approximation stated.
- AI vs agent gateway: AI gateway governs model inference; agent gateway governs MCP tool access, agent identity, delegation — passing one does not authorise the other.
- Latency/reliability: gateway p95 overhead budget (e.g. <30ms excl. provider), timeouts/bounded retries/circuit breakers, provider 429 cooldown, regional failover with residency constraints.
- Observability/FinOps: cost by team/model/feature, cache hit rate, fallback rate, P95; do not store sensitive prompts by default; estimate-vs-invoice reconciliation.
- Control-plane outage: data plane enforces last policy/budgets with TTL, writes fail closed when budget state stale beyond bound, reads degrade gracefully, alert + audit gap marking.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: AI gateway / platform
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: EU app with personal data — eligible models = EU-resident deployments only; cheapest global model excluded before cost optimisation. Provider outage → fallback to second EU deployment at higher cost, logged as compliant fallback. Control plane down 20min: regional gateway enforces cached budgets, new key creation paused, spend ledger queues for reconciliation; no app bypasses gateway direct to provider because provider keys live only in gateway.

The quantitative spine to state out loud is:

$$\text{overspend bound}\le\sum_{\text{in-flight}}(\text{reserved}-\text{actual})^{+}\quad\text{with fail-closed admission}$$

Because output tokens are unknown at admission, enforcement is reservation plus settlement; the design goal is a bounded, auditable overspend window, not exact pre-pricing. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Architecture

Apps → regional AI gateways (data plane) → model providers/self-hosted; control plane: policy/budget/model registry; agent gateway separate for MCP tools; telemetry → FinOps/observability; keys in KMS/HSM.

## Scaling

Scale stateless tier horizontally; partition by tenant/key with hot-partition mitigation; cache hot reads with ACL-aware keys; queue/backpressure async work; multi-AZ failover with stated RTO/RPO; load-test traversal/routing p95/p99 and cost per request before launch.

## Deployment — AWS / GCP / Azure

['AWS: API Gateway/ALB, ECS/EKS or Lambda, RDS/Aurora or DynamoDB as data model dictates, ElastiCache, SQS/EventBridge, KMS, CloudWatch/X-Ray.', 'GCP: Cloud Load Balancing/API Gateway, Cloud Run/GKE, Cloud SQL/Spanner or Firestore, Memorystore, Pub/Sub, Cloud KMS, Cloud Monitoring/Trace.', 'Azure: API Management/Front Door, Container Apps/AKS, Azure SQL/Cosmos DB, Azure Cache for Redis, Service Bus/Event Grid, Key Vault, Azure Monitor.', 'All clouds: IaC, staged canary + rollback, secrets in KMS/Key Vault, audit logs exported to customer SIEM, cost alerts by tenant/feature.']

## Alternates

- {'title': 'Direct provider calls per app', 'when': 'Tiny org/one app; loses budgets, audit, routing, key custody at scale.'}
- {'title': 'Single global gateway', 'when': 'Simpler; fails residency/latency/blast-radius at enterprise scale.'}

## Traps

- Cost-first routing that violates residency.
- Fallback to non-compliant model during outage.
- Logging full prompts by default.
- Budget check with no concurrency reservation.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on compliance-first routing, control/data plane, budgets that fail closed. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Planes: control plane (registry, policy, budgets, model catalogue, keys) vs data plane (regional gateways enforcing cached policy, routing, metering); feedback plane (usage/quality/cost telemetry).

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Routing: filter eligible models by residency/security/data classification/capability first, then optimise cost/latency/quality; fallback must remain compliant — no silent downgrade to non-compliant model. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Observability/FinOps: cost by team/model/feature, cache hit rate, fallback rate, P95; do not store sensitive prompts by default; estimate-vs-invoice reconciliation.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Identity/budgets: virtual keys per app/team, hierarchical budgets org→unit→app→agent→user, reservation+settlement under concurrency, rate limits RPM/TPM with approximation stated. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. AI vs agent gateway: AI gateway governs model inference; agent gateway governs MCP tool access, agent identity, delegation — passing one does not authorise the other.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around compliance-first routing, control/data plane, budgets that fail closed: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Filter by compliance first, optimise second, enforce regionally with cached policy, and keep model governance separate from tool/agent governance.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Suresh Rajashekaraiah — enterprise AI gateway post (practice-style) — https://www.linkedin.com/posts/suresh-rajashekaraiah_enterprisearchitecture-aigateway-agenticai-activity-7529740199459762176-h7_h

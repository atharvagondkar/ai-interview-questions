---
title: 'Design tool governance for 47 MCP tools: who approved that access?'
group: System Design
order: 217
---
# Design tool governance for 47 MCP tools: who approved that access?

> Category: Agents / MCP governance · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

An enterprise agent can discover 47 tools across MCP servers, including write and admin tools. Design discovery, authorisation, execution gating and audit so each agent/credential sees and can call only what policy allows.

## Angle

Policy-filtered discovery + independent execution gating (defence in depth). Strong answers bound consistency, latency and cost explicitly, state what fails closed versus degrades, and reconcile state after partial failure at ten times the volume. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Threat model: prompt injection via tool output/description, over-privileged credential, tenant crossover, tool poisoning/rug-pull description changes, exfiltration via legitimate tool.
- Registry: every tool/server has owner, version, risk tier, data classification, approved tenants/roles; unregistered/shadow servers blocked.
- Discovery plane: gateway returns only policy-allowed tools per agent+user+tenant+task; agent does not know forbidden tools exist — cuts schema tokens and selection errors.
- Execution plane: independent gate re-checks identity, tenant, role, tool, arguments, amount/limits, approval requirement — discovery filtering alone is not security.
- Identity propagation: short-lived scoped credentials, user permissions carried host→client→server→backend; no shared admin key; instant revocation.
- Audit/observability: correlation ID across model/tool/backend, logged arguments (redacted), result summary, cost/latency, denied-call alerts, description-change alerts.
- Scale/failure: policy cache with TTL + fail-closed for writes, gateway HA, per-tool rate limits/circuit breakers, schema-token budgeting/tool search for large catalogs.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Agents / MCP governance
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: support agent credential allows 9 read tools + 2 approval-gated writes; discovery returns 11 schemas (~4k tokens) not 47 (~25k). Injection in a ticket tries admin_delete — tool undiscoverable and execution gate denies + alerts. Revoking a compromised server credential propagates via gateway policy version in <1 minute, in-flight writes fail closed, reads degrade to cached policy with alert.

The quantitative spine to state out loud is:

$$\text{effective authority}=\text{grant}\cap\text{scope}\cap\text{validity window}\cap\text{not-revoked}$$

Authority is an intersection, re-evaluated at use time: a grant that has expired, exceeded scope, or been revoked authorises nothing, however convincing the original approval looked. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Architecture

Clients/agents → MCP gateway (policy-filtered discovery, execution gate, audit) → domain MCP servers → business APIs/DBs; control plane: registry, policy-as-code, identity provider; observability: traces/metrics/alerts.

## Scaling

Scale stateless tier horizontally; partition by tenant/key with hot-partition mitigation; cache hot reads with ACL-aware keys; queue/backpressure async work; multi-AZ failover with stated RTO/RPO; load-test traversal/routing p95/p99 and cost per request before launch.

## Deployment — AWS / GCP / Azure

['AWS: API Gateway/ALB, ECS/EKS or Lambda, RDS/Aurora or DynamoDB as data model dictates, ElastiCache, SQS/EventBridge, KMS, CloudWatch/X-Ray.', 'GCP: Cloud Load Balancing/API Gateway, Cloud Run/GKE, Cloud SQL/Spanner or Firestore, Memorystore, Pub/Sub, Cloud KMS, Cloud Monitoring/Trace.', 'Azure: API Management/Front Door, Container Apps/AKS, Azure SQL/Cosmos DB, Azure Cache for Redis, Service Bus/Event Grid, Key Vault, Azure Monitor.', 'All clouds: IaC, staged canary + rollback, secrets in KMS/Key Vault, audit logs exported to customer SIEM, cost alerts by tenant/feature.']

## Alternates

- {'title': 'Server-side checks only', 'when': 'Works for one server/team; fails catalog-wide consistency, revocation and audit.'}
- {'title': 'Prompt-level tool restrictions', 'when': 'Never a security boundary — useful UX guidance only.'}

## Traps

- Treating MCP standardisation as a security argument.
- Filtering discovery but not gating execution (or vice versa).
- Shared admin credential for all agents/tenants.
- Logging full sensitive payloads into audit trail.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on policy-filtered discovery + independent execution gating (defence in depth). Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Threat model: prompt injection via tool output/description, over-privileged credential, tenant crossover, tool poisoning/rug-pull description changes, exfiltration via legitimate tool.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Registry: every tool/server has owner, version, risk tier, data classification, approved tenants/roles; unregistered/shadow servers blocked. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Audit/observability: correlation ID across model/tool/backend, logged arguments (redacted), result summary, cost/latency, denied-call alerts, description-change alerts.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Discovery plane: gateway returns only policy-allowed tools per agent+user+tenant+task; agent does not know forbidden tools exist — cuts schema tokens and selection errors. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Execution plane: independent gate re-checks identity, tenant, role, tool, arguments, amount/limits, approval requirement — discovery filtering alone is not security.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around policy-filtered discovery + independent execution gating (defence in depth): time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

The design in one line: registry every tool, filter discovery by policy, gate execution independently, propagate scoped identity, and audit every call — helpfulness is the model's job, allowedness is the policy layer's.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Krunal Sabnis — tool-governance post (practice-style) — https://www.linkedin.com/posts/krunalsabnis_your-ai-agent-has-access-to-47-tools-who-activity-7444678389828923393-MHJF

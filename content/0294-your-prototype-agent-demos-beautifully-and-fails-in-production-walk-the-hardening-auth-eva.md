---
title: 'Your prototype agent demos beautifully and fails in production: walk the hardening — auth, evals, observability, idempotency, cost caps, rollout'
group: System Design
order: 294
---

# Your prototype agent demos beautifully and fails in production: walk the hardening — auth, evals, observability, idempotency, cost caps, rollout

> Category: Agents / prototype to production · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Attribution note: *Agent Engineer* is Addy Osmani's personal free open-source (Apache-2.0) 19-lesson course on a Google ADK/Vertex stack (addyosmani.com/agents, github.com/addyosmani/agent-engineer, created 2026-03-19). The author is now a Member of Technical Staff at Anthropic working on Claude Code (ex-Google Cloud AI director) — it is **not an Anthropic course**, and ADK is Google's. The FDE / business-value angle in seed posts is the poster's framing, not the course's: the course targets software engineers building and shipping agents and has no customer-discovery, pilot, adoption or value module. Do not confuse it with Osmani's separate *agent-skills* pack (the other "19"). Seed post exact wording is unverified in public search. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

A prototype agent impressed leadership on curated examples. In production it leaks data across users, double-executes actions on retries, costs 10x the estimate, and quality is unmeasurable. Walk the full hardening plan to a safe multi-tenant production service: auth/ACLs, eval gates, observability, idempotency, cost caps, rollout/rollback — sequenced, with what you stop shipping until each gate passes.

## Angle

production is a different system: tenancy, idempotency, evals and cost control are architecture, not polish

## Model solution — key points

- Stop the bleed: freeze expansion, put the prototype behind auth and a tenant allowlist, disable irreversible tools until idempotency + approval gates exist.

- Auth/ACLs: identity propagated to retrieval and every tool call; permission checks server-side at data layer, never prompt instructions; tenant keys on state, cache, traces; deletion and retention per tenant.

- Idempotency: idempotency keys on every write, dedupe store, exactly-once action semantics over at-least-once delivery; retries safe by construction, tested by fault injection.

- Evals: golden set from real production failures (redacted), trajectory + outcome scoring, CI gate on prompt/model/tool changes, online sampling with human review for drift.

- Observability: end-to-end traces (model/tool/state), cost/latency/quality per tenant and task, alerting on error clusters and cost anomalies — you cannot harden what you cannot see.

- Cost caps: per-tenant/task budgets, step/token ceilings, model routing (small model default, frontier on escalation), cache where safe, kill switch per tenant/tool.

- Rollout: shadow mode -> canary cohort -> phased tenants with quality/cost rollback triggers defined before launch; version prompts/tools/models together.

- Deployment architecture: stateless workers, externalised state, queues for long tasks; AWS (ECS/EKS, DynamoDB, SQS), GCP (Cloud Run/GKE, Firestore, Pub/Sub), Azure (Container Apps/AKS, Cosmos DB, Service Bus) equivalents with VPC/private networking for data tools.

## Architecture

Gateway with tenant identity; ACLs enforced at retrieval and tool layers; tenant-keyed state, caches and indexes; eval-gated CI/CD with canary cohorts and rollback; per-tenant traces, cost ceilings and a pre-agreed degradation ladder. Strangler migration with dual-run comparison, not big-bang cutover.

## Scaling

Stateless workers over externalised, sharded state; bounded sub-agent fan-out; queue/rate-limit tool backends; per-tenant budgets and load shedding before queueing destroys tail latency. Cost per resolved task by tenant is an SLO.

## Deployment — AWS / GCP / Azure

- **AWS:** ECS/EKS, Cognito/IdP, DynamoDB, ElastiCache, CloudWatch/X-Ray; verify specifics.

- **GCP:** Cloud Run/GKE or Agent Runtime, Identity Platform, Firestore/Memorystore, Cloud Trace/Monitoring; verify specifics.

- **Azure:** Container Apps/AKS, Entra ID, Cosmos DB/Redis, Azure Monitor/Application Insights; verify specifics.

## Diagram

```text
Prototype -> identity/ACLs -> tenant isolation -> eval gates/canary
  -> observability + cost ceilings + degradation ladder -> production
```

## Worked example

Hypothetical worked example: demo cost $0.02/task assumed 3 model calls; production traces show 11 calls avg with retry storms — budgets + routing + dedupe bring it to $0.05/task measured, and the canary gate blocks rollout until p95 cost and eval pass-rate hold for a week.

## Alternates

- **Rebuild on a managed agent platform.** Wins when tenancy/observability gaps exceed team capacity; migration cost vs hardening cost decides.

- **Narrow scope to read-only copilot first.** Wins when trust must be earned: remove writes, prove quality/cost, re-add actions behind gates.

## Traps

- Scaling the demo before tenancy/ACLs exist

- Retries without idempotency on writes

- Launching on demo metrics with no eval gate or rollback trigger

- Cost discovered from the invoice instead of per-task traces

- Prompt-level 'don't leak data' as a security control

## Follow-ups

**1. Cross-user leak found in traces. Immediate + systemic fix?**

Revoke/rotate, purge caches/state, notify per policy; systemic: tenant keys + ACL tests in CI, red-team eval cases.

**2. Eval set is stale vs production. Refresh discipline?**

Continuous sampling of prod failures into golden set, inter-rater checks, retire saturated cases.

**3. A tool vendor has an outage mid-task. Behaviour?**

Checkpoint, degrade to partial/handoff, circuit-breaker, no blind retries on writes.

**4. Finance demands 50% cost cut without quality loss. Levers in order?**

Trace-driven: kill loops/fan-out, routing, caching, context trimming, then model swap behind eval gate.

**5. Rollback trigger design?**

Pre-registered thresholds on eval pass, error rate, cost/task, override rate; automatic halt, human decision to resume.

**6. What do you refuse to ship until fixed?**

Irreversible actions without idempotency/approval; multi-tenant launch without ACL tests.

## Rubric (/100)

| Criterion | Points |
|---|---:|

| Framing & correctness | 25 |

| Depth: primitives/trade-offs | 30 |

| Production/scale & failure modes | 25 |

| Metrics/evals & judgement | 20 |

## Closing

A demo proves the model can do the task; production proves the system can be trusted with it. My hardening sequence is tenancy and ACLs at the data layer first, idempotency before any irreversible tool is re-enabled, eval gates built from real failures, traces that price every task per tenant, and cost caps with a kill switch. Rollout is shadow, canary, then phased tenants against pre-registered rollback triggers. Until those gates pass, scope stays narrow — a read-only copilot that is measurably safe beats an autonomous agent that demos beautifully and leaks.

## Sources

- Practice-style question built from Hossein Hashemi seed post 2026-12-28 and Addy Osmani's Agent Engineer course (personal open-source, Google ADK stack; author now at Anthropic — not an Anthropic course; FDE/business-value is poster framing), verified in sweep dossier. No company attribution. — https://lnkd.in/p/dBBcBPmF

- Addy Osmani, *Agent Engineer* course (personal open-source, Google ADK stack — not an Anthropic course) — https://addyosmani.com/agents/

- Addy Osmani, agent-engineer repo (Apache-2.0) — https://github.com/addyosmani/agent-engineer

- Addy Osmani (author page: MTS at Anthropic, Claude Code; ex-Google Cloud AI) — https://addyosmani.com/

- Comparator: Microsoft, *AI Agents for Beginners* (18 lessons) — https://github.com/microsoft/ai-agents-for-beginners

- Comparator: Hugging Face, *Context Course* — https://huggingface.co/learn/context-course/unit0/introduction.md

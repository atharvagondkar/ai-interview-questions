---
title: 'Design the execution plane for 10k agent tasks/day with a hard cost ceiling per task: prefetch, retry state, and budget admission'
group: System Design
order: 297
---
# Design the execution plane for 10k agent tasks/day with a hard cost ceiling per task: prefetch, retry state, and budget admission

> Category: Agent execution plane / cost ceilings · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Seed figures (85%/145K-to-22K/-80%) author-reported, unverified; hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Design the execution plane for a platform running 10,000 agent tasks per day across many tenants, with a hard cost ceiling per task that must never be exceeded. Cover how context is supplied, how retries work, how each step is admitted against the budget, and what happens when a task hits its ceiling. Include architecture, scaling, and deployment on AWS, GCP and Azure.

## Angle

cost is admitted, not discovered: price every tool step as two model calls at current context length before executing it, prefetch known context deterministically, retry flat from structured state, and degrade to labelled partial results at the ceiling

## Model solution — key points

- Clarify the contract: 10k tasks/day is modest throughput — design for bursts and tenant fairness, not QPS. The hard part is the ceiling: per task, in currency, never exceeded, retries included — plus latency SLO, isolation, and ceiling-hit behaviour. State the cost unit before drawing boxes.
- Prefetch deletes discovery steps. A deterministic context-assembly stage fetches known-in-advance context in parallel under ACL and freshness contracts, distils it, and injects it before call one; model-directed tools remain only for genuinely discovered context. First-call size becomes predictable — the seed's upfront-injection pattern (savings author-reported, unverified).
- Separate transcript from structured state. Transcript is append-only audit storage; structured state (goal, minimum facts, evidence references, side-effect receipts, idempotency keys, attempt count, budget ledger) is the retry/resume plane. Stateless workers resume from state, so retry or crash recovery never re-pays history and per-attempt cost is flat.
- Budget admission prices the step before it runs: two model calls at current context length, expected result size, cache split, plus tool cost — reserve, execute, settle actuals, release the difference. Conservative-quantile estimates per task class, calibrated from telemetry, so error changes how much work fits, never whether the ceiling holds. Step, wall-clock and token ceilings alongside, enforced in code, never prompts.
- Flat-retry workers with error-class routing: transient failures retry from state with backoff, jitter, idempotency keys and a bounded attempt budget admitted against the ceiling; malformed output prevented by structured outputs; misuse escalates. Circuit breakers per tool/tenant; retry-cost share is a first-class alerting metric.
- Ceiling-hit behaviour is designed: labelled partial result, cheaper async batch completion, or human escalation, per task class in advance. Never partial for ACL, money or eligibility — fail closed. Per-tenant quotas, fair queueing and separate interactive/batch queues stop one runaway tenant starving shared model capacity.
- Observability: steps/task, legs/task, discovery rate, retry share, admission error, ceiling-hit rate, cost per successful task by tenant/class — feeding calibration, prefetch tuning and success floors.

## Diagram

```text
Ingress (tenant, class, ceiling) -> prefetch+inject known context
        |
stateless workers <-> structured state (facts, receipts, ledger)
        |  per tool step
        v
admission: price 2 legs at current context -> reserve -> execute -> settle
        |
   fits -> governed tool, distilled result, flat retry from state
   breach -> labelled partial / async batch / human (fail closed: ACL/money)
```

## Worked example

Hypothetical numbers, labelled as such: a support task class has a $0.20 ceiling. Prefetch injects account, order and policy context before call one; admission prices each step at two legs at current context and reserves against the ledger. A typical task — five admitted steps, one flat retry — settles at $0.13; a pathological task wanting a ninth step is refused admission at $0.19 and returns a labelled partial instead of silently spending $0.60. Hypothetical fleet effect: 1.5% ceiling-hit rate, p99 cost pinned at the ceiling, success within its floor. Numbers invented; seed figures author-reported, unverified.

## Architecture

Ingress validates tenant, class, ceiling, then enqueues. Prefetch assembles known context under ACL/freshness contracts into initial state. Stateless workers call admission before every step (reserve two-leg estimate, settle actuals); tool adapters distil results, enforce idempotency. State in a transactional store; transcripts append-only. Retry/escalation queues handle failures and ceiling hits.

## Scaling

Scale for bursts, fairness and dependency failure. Workers scale statelessly from checkpoints; ledger per task, tenant quotas sharded. Prefetch caps per-source concurrency, sheds to budgeted discovery under distress. Admission quotas, separate interactive/batch queues and circuit breakers contain retry storms.

## Deployment — AWS / GCP / Azure

- AWS: API Gateway + SQS, ECS/EKS or Lambda workers, DynamoDB state/ledger, S3 transcripts, ElastiCache prefetch cache, CloudWatch ceiling/retry alarms. Verify current specifics before committing.
- GCP: Cloud Run/GKE workers, Pub/Sub, Firestore/Cloud SQL state/ledger, Cloud Storage transcripts, Memorystore cache, Cloud Monitoring/Trace. Verify current specifics before committing.
- Azure: Container Apps/AKS workers, Service Bus, Cosmos DB/Azure SQL state/ledger, Blob transcripts, Azure Cache for Redis, Azure Monitor. Verify current specifics before committing.
- Cross-cloud: admission formula, state schema, ceiling policy and eval floors identical per cloud; managed runtimes must not silently change retry/budget semantics.

## Alternates

- **Post-hoc billing alerts instead of admission control.** Wins only if the ceiling is soft and overspend is tolerable; loses the moment 'hard ceiling' is contractual — by the time the alert fires, the money is spent.
- **Fixed step cap only (e.g. max 8 tool calls), no currency ledger.** Wins for simplicity when context sizes are uniform; loses when transcript length varies — 8 steps at 30K tokens can cost more than 15 steps at 3K, so the cap must price legs at current context.

## Traps

- Enforcing the ceiling in the prompt instead of admission control in code — the model cannot see the ledger.
- Pricing a step as one call or ignoring transcript growth, so admission under-reserves and the ceiling leaks.
- Retrying by transcript replay, making per-attempt cost grow until retries alone breach the ceiling.
- Silent partials at the ceiling, or partial ACL/money checks; partials labelled, safety checks fail closed.
- A global budget lock serialising workers; no per-tenant fairness, so one runaway tenant starves the fleet.

## Follow-ups

**1. Your admission estimate is wrong by 30% on a new task class. Does the ceiling still hold?**
Reserve at a conservative quantile, settle actuals, stop admitting at settled-plus-reserved = ceiling; recalibrate per class. Error changes how much fits, never whether the ceiling holds.

**2. What goes in structured state vs the transcript?**
State: goal, facts, evidence refs, receipts, idempotency keys, attempts, ledger. Transcript: full messages/payloads for audit. Retry reads state only.

**3. A tenant's tasks keep hitting the ceiling mid-check on payments. Behaviour?**
Fail closed: no partial approval. Labelled incomplete, human/async escalation, alert — repeated ceiling hits on safety checks are a product/pricing bug.

**4. Prefetch source is down. Do tasks fail?**
Degrade by class: budgeted discovery fallback, stale-within-TTL where permitted, or async queue. Never inject unchecked/cross-tenant context.

**5. How do you keep retries from becoming a load multiplier during a model-provider outage?**
Circuit breakers, bounded attempt budgets admitted against the ceiling, jittered backoff, separate retry queues, shed batch before interactive.

**6. Where does prompt caching fit — does it relax admission pricing?**
Admission prices cache-read and uncached tokens separately; caching removes no legs/steps, and prefix-breaking compaction must be priced, not assumed free.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Contract clarification: hard ceiling, fairness, ceiling-hit UX | 15 |
| Prefetch service: ACL/freshness, discovery deletion | 20 |
| State vs transcript; flat-retry workers, idempotency | 20 |
| Two-call budget admission: reserve/settle, calibration | 25 |
| Scaling, tenant isolation, AWS/GCP/Azure deployment | 20 |

## Closing

The design principle is that cost is admitted, not discovered. Known context is prefetched deterministically and injected before the first call, so discovery tool steps — each costing a decide leg and an interpret leg — never happen. Structured state, not the transcript, is what retries and resumes read, so per-attempt cost stays flat instead of snowballing. And before any tool step executes, admission control prices it as two model calls at the current context length and reserves that against the task's ledger; if it does not fit, the step does not run. At the ceiling the task returns a labelled partial result, or escalates — never a silent overspend, and never a partial safety check. That is how ten thousand tasks a day each keep a hard ceiling, every single day.

## Sources

- Olivier St-Amand, 2026-12-28 — https://lnkd.in/p/dQHnbNnY (85%/145K-to-22K/-80% author-reported, unverified)
- Ofek Shaked (slug-derived) — https://www.linkedin.com/posts/ofek-shaked-6371b41b2_llm-agenticai-systemdesign-activity-7491141622387073024-GQ94 (author claims unverified)
- Anthropic, Building Effective AI Agents — https://resources.anthropic.com/hubfs/Building%20Effective%20AI%20Agents-%20Architecture%20Patterns%20and%20Implementation%20Frameworks.pdf

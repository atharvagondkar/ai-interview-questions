---
title: Multi-tenant RAG under latency and cost targets
group: AI Engineering
order: 33
---
# Multi-tenant RAG under latency and cost targets

> Category: RAG / system design · Difficulty: very hard · Company: OpenAI · Status: single report · Sourcename: DEV / LLM Dojo — what OpenAI, Anthropic, Mistral and Meta ask

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design a RAG system serving many tenants with strict latency and cost targets. Architecture, isolation, and where the money goes.

## Solution

### Points

- Isolation: tenant-scoped indexes/namespaces, ACL pre-filtering in retrieval (never post-filter only), per-tenant rate/cost quotas, noisy-neighbour controls.
- Latency budget split: embedding, ANN search, rerank, LLM prefill/decode; cache hot queries/embeddings; small reranker, cascade to big model only when needed.
- Cost: chunking/context size discipline, prompt caching, model routing by difficulty, batch offline indexing; cost per successful answer as metric.
- Evals per tenant slice: recall@k, faithfulness, abstention correctness; regression gate on index/model changes.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is tenant isolation + retrieval quality inside a latency/cost budget.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical budget: p95 2.0s = embed 60ms + ANN 80ms + rerank 150ms + prefill 400ms + decode 1.2s. Cost driver is decode tokens — cap answer length and context (top-5 chunks) before buying bigger GPUs.

## Diagram

```text
Tenant request -> [Auth + per-tenant quota]
        |
        v
Embed -> ANN search (tenant namespace, ACL pre-filter)
      -> small reranker -> LLM (cascade to big if needed)
        |
        v
Answer; cache hot queries/embeddings, prompt caching
Latency split: embed | ANN | rerank | prefill/decode
Cost metric: cost per successful answer
Evals per tenant: recall@k, faithfulness, abstention
```

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

tenant isolation + retrieval quality inside a latency/cost budget

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Isolation: tenant-scoped indexes/namespaces, ACL pre-filtering in retrieval (never post-filter only), per-tenant rate/cost quotas, noisy-neighbour controls. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to tenant isolation + retrieval quality inside a latency/cost budget; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Latency budget split: embedding, ANN search, rerank, LLM prefill/decode; cache hot queries/embeddings; small reranker, cascade to big model only when needed. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Cost: chunking/context size discipline, prompt caching, model routing by difficulty, batch offline indexing; cost per successful answer as metric. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on tenant isolation + retrieval quality inside a latency/cost budget.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Multi-tenant RAG under latency and cost targets”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is tenant isolation + retrieval quality inside a latency/cost budget. I would start by isolation: tenant-scoped indexes/namespaces, ACL pre-filtering in retrieval (never post-filter only), per-tenant rate/cost quotas, noisy-neighbour controls. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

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

## Deep dive — derivations, edge cases and decision rules

The binding constraint is rarely raw ANN speed; it is the sum of stage latencies at high utilisation plus decode, which is serial in output tokens. Write the budget as $L = L_{embed}+L_{ann}+L_{rerank}+L_{prefill}+n_{out}\cdot t_{decode}$, where prefill grows roughly linearly in context tokens for the MLP and quadratically for attention, while decode pays one weight-read per token at small batch. Queueing makes the tail worse than the mean: for a stage with utilisation $\rho=\lambda/\mu$, mean waiting scales like $\rho/(1-\rho)$ in the simplest M/M/1 picture, so moving a shared reranker from $\rho=0.5$ to $\rho=0.9$ multiplies waiting roughly ninefold even though service time is unchanged. That is the mathematical form of the noisy-neighbour problem, and why per-tenant token buckets must bound $\lambda$ before queues form, not after p95 has already blown up. Cost has the same structure. If a query costs $c$ in GPU-seconds and succeeds with probability $s$, the honest unit is

$$
\text{cost per successful answer} = \frac{c_{embed}+c_{ann}+c_{rerank}+c_{prefill}+n_{out}c_{decode}}{s}
$$

so a cheaper cascade that drops $s$ from $0.9$ to $0.7$ can be more expensive per success than the big model it replaced. ACL pre-filtering also has a recall derivation: post-filtering a global top-$k$ leaves an expected $k\cdot f$ accessible chunks when only fraction $f$ of the corpus is visible to the tenant, whereas pre-filtering searches the accessible subspace directly and returns a full $k$. For $f=0.05$ and $k=20$, post-filtering yields about one usable chunk — a correctness failure disguised as a ranking choice.

**Hypothetical sensitivity example.** Suppose, hypothetically, top-5 chunks of 400 tokens give a 2,000-token context, prefill costs 0.20 ms/token amortised and decode 25 ms/token for a 200-token answer: prefill is 400 ms, decode 5,000 ms at batch one, or about 1,250 ms if continuous batching cuts effective decode to 6.25 ms/token. Doubling to top-10 adds 400 ms of prefill but, say, raises success $s$ from $0.82$ to $0.86$; cost per success in time units moves from $(400+1250)/0.82\approx2012$ to $(800+1250)/0.86\approx2384$, so top-10 loses. The crossover flips only if the extra chunks lift $s$ above $2050/2012\approx1.02$ — impossible — unless prompt caching cuts the marginal prefill by, say, 80%, making top-10 cost $(480+1250)/0.86\approx2012$, exactly break-even. The lesson to state aloud: context expansion pays only when caching or a large recall gain subsidises it.

Edge cases interviewers probe: a tenant with 100× the corpus of others (shard by tenant size, dedicated index above a threshold); ACLs that change faster than index rebuilds (versioned ACL bitmaps checked at query time); cache poisoning across tenants (cache keys must include tenant and ACL version, never query text alone); and a reranker outage (fall back to ANN order with a quality flag, not to an unfiltered search). If asked why not one giant index with metadata filters, answer with the $k\cdot f$ argument and filter-selectivity collapse in HNSW graph traversal. If asked about embedding-model upgrades, describe dual-index shadow evaluation per tenant slice before cutover.

Decision rules: if p95 decode exceeds 60% of the latency budget, then cap output tokens and batch before touching retrieval. If a tenant exceeds roughly 20% of shared-stage utilisation, then give it a dedicated pool or stricter quota. If accessible fraction $f<0.2$, then pre-filtering is mandatory, not an optimisation. If cascade success $s$ falls more than the cost ratio versus the big model, then route that slice back up. If recall@k per tenant slice drops after an index change, then block rollout for that slice even if the global average improves.

One more accounting point: index memory per tenant is roughly chunks times embedding dimension times bytes, so a tenant with ten million chunks at 1,024 dimensions in fp16 already implies about 20 GB of vectors before graph overhead — capacity planning must price tenants by corpus size, not just query rate, or the largest tenant silently becomes the platform.

### Sources

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Dense Passage Retrieval for Open-Domain Question Answering](https://arxiv.org/abs/2004.04906)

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

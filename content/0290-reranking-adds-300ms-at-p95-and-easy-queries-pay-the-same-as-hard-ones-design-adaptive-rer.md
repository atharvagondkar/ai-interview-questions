---
title: 'Reranking adds 300ms at p95 and easy queries pay the same as hard ones: design adaptive rerank depth'
group: System Design
order: 290
---
# Reranking adds 300ms at p95 and easy queries pay the same as hard ones: design adaptive rerank depth

> Category: RAG latency / adaptive reranking · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Author claims unverified; hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Your hybrid RAG pipeline retrieves 50 candidates and reranks to 5 with a cross-encoder on every query. Reranking adds 300ms at p95, and easy queries pay the same as hard ones. Design adaptive rerank depth that keeps answer quality, cuts tail latency and cost, and degrades safely under load. Include the architecture, scaling behaviour, and deployment on AWS, GCP and Azure.

## Angle

depth is a per-query policy on a measured depth-quality-latency curve: skip-when-confident, cheap-to-heavy cascade and early-exit, with quality floors per query class — not a smaller constant for everyone

## Model solution — key points

- Frame the waste precisely: reranker latency scales with candidates x chunk length, so a fixed 50-to-5 cross-encoder pass charges every query for the hardest query's needs. The design goal is a per-query depth policy with three exits — skip, shallow, deep — chosen from first-stage signals, under an explicit latency/cost budget and a labelled quality floor. State the target up front, for example rerank p95 from 300ms to under 120ms with no per-class quality regression (illustrative target, set from your own curves).
- Signals for the policy: first-stage score margin between top candidates, score distribution flatness, agreement between dense and BM25 branches, query class/length, and historical difficulty. High margin plus branch agreement means retrieval is already decisive — skip reranking or rerank only a handful. Flat scores or branch disagreement means deepen: larger pool, full cross-encoder, possibly a second retrieval round. Calibrate thresholds on labelled data; a copied magic number is a trap.
- Cascade cheap-to-heavy: a lightweight scorer (small cross-encoder, late-interaction or distilled model) scores all candidates, the heavy cross-encoder rescores only a shortlist. Early-exit variant: shallow layers filter, full depth rescores survivors. The filter must be recall-preserving — candidates discarded early cannot be recovered — so validate filter recall@shortlist against the heavy model's top-5 on labelled queries, especially hard ones.
- Budget the knobs together: candidate count, chunk truncation length, batching of candidate scoring, and model size are one latency equation. Report depth as curves per query class — nDCG/recall@k and answer quality vs p50/p95 ms vs cost — and pick operating points per class. Distinguish this from Adaptive-RAG routing (whether/how many retrieval steps), which composes with, but does not replace, rerank-depth policy.
- Quality gate before any cut ships: labelled set with per-class floors (easy and hard separately, worst-query percentiles not just mean recall), shadow mode comparing adaptive vs fixed depth on live traffic, canary with automatic rollback if quality or p99 regresses. Log chosen depth, signals and scores per request so regressions are attributable to a policy branch, not a mystery.
- Degrade safely under load: rerank is a prime load-shedding lever — under queueing pressure, lower depth caps, prefer skip/shallow exits, or serve first-stage order with labelled degradation, in a pre-agreed ladder. Per-request deadlines with cancellation propagation so abandoned rerank work stops consuming GPU/CPU; admission control so retries cannot re-enter at full depth during distress.
- Cost accounting honestly: savings are candidate-scoring compute and tail capacity, minus cheap-scorer overhead and shadow/eval cost; report cost per successful answer at the quality floor. If traffic is mostly hard queries, adaptive depth saves little — say so, and the honest answer may be a faster reranker or better first stage instead.

## Architecture

Dense + BM25 branches run in parallel under per-branch deadlines, fuse with RRF, then a depth-policy module routes by first-stage signals to skip / cascade / deep. Cheap and heavy scorers are separately scalable services with candidate batching, deadline-aware queues and cancellation; thresholds are versioned, canaried config. Requests log signals, path, depths and latencies for recalibration.

## Scaling

Rerank compute scales with queries x candidates x chunk length, so depth policy is the capacity plan: size tiers from class mix at peak QPS with headroom, autoscale on queue wait, separate interactive/batch queues. Under saturation the ladder caps depth before queueing destroys p99; goodput is the metric. Rising hard-query share must alert before the heavy tier saturates.

## Deployment — AWS / GCP / Azure

- **AWS:** ECS/EKS retrieval/policy, SageMaker/GPU reranker endpoints autoscaling on queue depth, OpenSearch, ElastiCache, CloudWatch alarms; verify specifics.
- **GCP:** Cloud Run/GKE, Vertex AI/GKE GPU rerankers, Vertex AI Search or self-managed index, Memorystore, Cloud Monitoring; verify specifics.
- **Azure:** Container Apps/AKS, Azure ML/AKS GPU pools, Azure AI Search, Azure Cache for Redis, Azure Monitor; verify specifics.

## Diagram

```text
branches -> RRF -> depth policy -> skip / cascade / deep -> quality gate
```

## Worked example

Hypothetical numbers, labelled as such: traffic splits 55% easy (high first-stage margin), 30% medium, 15% hard (flat scores). Policy: easy queries skip the heavy reranker (cheap scorer confirms top-5), medium cascade 50 to 12 to 5, hard keep full 50-to-5 and may deepen the pool. Hypothetical result: rerank p95 falls from 300ms to about 110ms, mean rerank cost falls roughly 45%, labelled answer quality is flat overall and within floor for the hard class, and hard-query quality slightly improves because saved budget funds deeper pools there. Numbers are illustrative; spend depth where uncertainty is, prove it per class.

## Alternates

- **Fixed smaller depth (20-to-5).** Wins for homogeneous traffic; loses with mixed difficulty — easy overpay, hard lose recall.
- **Faster reranker everywhere.** Wins if a distilled model meets floors at all depths; loses on hard-query quality — cascade keeps both wins.

## Traps

- Replacing 50-to-5 with a smaller fixed constant (say 20-to-5) for everyone — easy queries still overpay and hard queries lose recall.
- Trusting first-stage confidence without calibration; uncalibrated margins skip reranking exactly on confident-but-wrong retrievals.
- An early-exit/cheap filter that is not recall-preserving, silently discarding the chunk the heavy reranker would have promoted.
- Reporting mean quality only; regressions hide in hard queries.
- No load-shedding ladder, so peak queueing eats the savings.

## Follow-ups

**1. How do you calibrate the skip threshold?**
Labelled queries with known relevant chunks; sweep margin/flatness thresholds, plot quality loss vs latency saved per class, pick the point inside the quality floor with headroom, and re-calibrate on drift. Never copy a threshold from a post.

**2. Dense and BM25 disagree but margins look confident. Skip or deepen?**
Deepen — branch disagreement is an uncertainty signal that overrides single-branch margin. Policy should combine signals, with disagreement forcing at least the cascade path.

**3. What if 90% of traffic is hard queries?**
Adaptive depth saves little; say so honestly. Invest in a faster/distilled reranker, better first-stage retrieval, or candidate truncation, and keep depth where quality needs it.

**4. How does this compose with Adaptive-RAG routing?**
Routing decides whether/how many retrieval steps; depth policy decides how much reranking each step gets. Compose them under one budget so multi-step hard queries do not multiply full-depth reranks.

**5. A new embedding model changes score distributions overnight. What breaks?**
Margin/flatness thresholds calibrated on old scores misroute depth. Version thresholds with the embedding/index version, shadow-recalibrate before cutover, and alert on depth-path mix shifts.

**6. Where does rerank sit in the degradation ladder vs smaller generation model?**
Usually shed rerank depth first (bounded, labelled quality effect, big tail win), then model size; but order by measured quality loss per millisecond saved on your curves, agreed with product before the incident.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Policy: signals, exits, calibration | 25 |
| Cascade correctness: recall-preserving filter | 20 |
| Curves/gates: per-class floors, canary | 20 |
| Architecture, scaling, shedding | 20 |
| Deployment AWS/GCP/Azure, cost | 15 |

## Closing

Fixed depth charges every query for the hardest query's needs, so I would make rerank depth a per-query policy on a measured curve. First-stage signals — score margin, flatness, dense-versus-BM25 agreement — route each query to skip, cascade, or deep: confident retrievals skip the heavy cross-encoder, uncertain ones get a cheap scorer over all candidates and the heavy model only on a shortlist, and flat or disagreeing evidence deepens the pool. The cheap filter must be recall-preserving, thresholds are calibrated on labelled data per query class, and nothing ships without per-class quality floors, shadow comparison and canary rollback. Under load, depth caps are the first rung of the degradation ladder. That is how reranking stops adding three hundred milliseconds to easy queries without taxing the hard ones that genuinely need the depth.


## Sources

- Seed post, 2026-12-25 — https://lnkd.in/p/dkXaCXGP (author unverified, do not attribute)
- naman-goyal1 (slug-derived) — https://www.linkedin.com/posts/naman-goyal1_latency-for-rag-activity-7412770635912966144-WG4D (author claims unverified)
- Kamthan, AB-RAG — https://arxiv.org/html/2606.29090v1 (small-scale study; design pattern, not production evidence)

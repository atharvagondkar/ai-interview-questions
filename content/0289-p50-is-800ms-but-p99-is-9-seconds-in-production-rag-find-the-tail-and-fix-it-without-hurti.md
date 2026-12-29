---
title: 'p50 is 800ms but p99 is 9 seconds in production RAG: find the tail and fix it without hurting answer quality'
group: AI Engineering
order: 289
---
# p50 is 800ms but p99 is 9 seconds in production RAG: find the tail and fix it without hurting answer quality

> Category: RAG latency / tail diagnosis · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Author claims unverified; hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Your production RAG assistant reports p50 end-to-end latency of 800ms, but p99 is 9 seconds and users are complaining. Leadership wants the tail fixed without hurting answer quality or doubling cost. Walk through how you would find where the tail comes from, which mechanisms you would apply in what order, and how you would prove quality did not regress.

## Angle

the average is a vanity metric: decompose the tail by stage and cause (fan-out max-of-k, queueing near saturation, cache misses, long-context outliers) before touching any knob, then fix with deadlines, hedging and degradation — gated on quality

## Model solution — key points

- Refuse the average first: p50 800ms with p99 9s means two different systems — the median path and the tail path. Percentiles do not add across stages, so summing stage p95s neither budgets nor diagnoses; you need per-request distributed traces with stage spans (embed, retrieve per branch/shard, rerank, context build, queue wait, prefill/TTFT, decode) and you slice the slowest 1% by cause, not by stage average.
- Name the usual tail causes and how each shows in traces: fan-out amplification (parallel branches/shards, latency = max-of-k; 100 shards each slow 1% of the time makes ~63% of requests slow), queueing near saturation (mean time in system W = S/(1-rho), so at 90% utilisation latency is ~10x service time), cache misses and cold paths, long-context/long-output outliers inflating prefill and decode, rerank candidate blow-up on hard queries, retries without budgets, and a common cause (load, GC, noisy neighbour) slowing every stage together.
- Segment before fixing: split p99 by query class, tenant, context length, cache hit/miss, branch completeness and time of day. A tail concentrated in cache-miss long-context queries at peak load is a queueing + prefill problem; a tail spread evenly with one slow shard is a fan-out problem. The fix order follows the segment sizes, and you state the SLO you are fixing to (for example p95 TTFT and p99 total) rather than "make it faster".
- Fix fan-out with deadlines and partial results: per-branch deadlines, fuse branches that answered with RRF renormalised for the missing branch, label coverage in the trace (and answer where it matters), and hedged duplicate reads after a ~p95 trigger for idempotent search/cache/embedding calls only — about 5% extra load by construction, first reply wins, loser cancelled. Never hedge generation naively: cost and non-idempotent output. Never return partial results for ACL, money or permission checks.
- Fix queueing with headroom and load shedding, not hope: plan sustained utilisation with headroom, separate interactive from batch queues, cap context/output length, propagate cancellation so timed-out work stops consuming capacity, and define a degradation ladder under distress (lower ANN breadth, skip rerank, smaller model, cached/partial answer) with hedge/retry admission shut off when the system is already saturated. Benchmark at production concurrency and report goodput — max rate meeting the SLO — not idle single-query latency or peak throughput.
- Shrink the expensive outliers: adaptive rerank depth (skip-when-confident, cascade cheap-to-heavy, cap candidates x chunk length), context/token budgets so prefill cannot explode, output caps, and cache layers with correct keys (tenant/ACL, corpus and model versions) so hit rate rises without stale or cross-tenant answers. Each cut is a point on a depth-quality-latency curve, not a constant copied from a post.
- Prove quality did not regress: labelled evaluation set with per-query-class floors (recall@k at the k the reranker sees, answer quality, refusal correctness), shadow/canary rollout comparing tail latency and quality together, and cost per successful answer including hedges, retries and cache-miss regeneration. Ship only if p99 improves while quality floors hold; report the Pareto point you chose and what you deliberately did not optimise.

## Diagram

```text
tail traces -> segment by cause -> fix in cause order -> quality gate -> ship/rollback
```

## Worked example

Hypothetical numbers, labelled as such: traces of the slowest 1% show 45% are peak-hour requests queueing behind long generations, 30% wait on one slow shard branch, 15% are cache-miss queries with very long contexts, and 10% rerank an unusually large candidate pool. The team caps context tokens, separates interactive and batch queues, adds per-branch deadlines with labelled partial fusion plus p95-triggered hedges on shard reads, and makes rerank depth adaptive. Hypothetical result: p99 falls from 9s to about 2.8s, p50 barely moves, labelled-set answer quality stays within its floor, and hedge traffic adds roughly 4% extra read load. Every number is illustrative; the order — segment the tail by cause, fix the biggest cause first, gate every cut on quality — is the answer's spine.

## Alternates

- **Scale everything up.** Wins when the tail is pure saturation; loses when the cause is fan-out, outliers or retry storms, which scale with you.
- **Cache aggressively (semantic answers).** Wins for repeat-heavy low-risk traffic with scoped keys; loses on long-tail/personalised traffic, where false hits become incidents.

## Traps

- Optimising the mean or p50 and declaring victory while p99 — the latency users remember — is unchanged.
- Summing stage p95s to build a budget; percentiles do not add, and correlated slowdowns break the independence assumption both ways.
- Adding parallelism or retries/hedges without deadlines, cancellation and admission control, amplifying load exactly when the system is distressed.
- Cutting rerank depth, top-k or context globally with no labelled quality floor, trading silent answer regressions for a prettier latency graph.
- Benchmarking idle with single queries; the tail lives at production concurrency.

## Follow-ups

**1. Your traces show every stage is a bit slow on tail requests, none dominant. What does that tell you?**
A common cause — load/queueing, cold cache, GC, noisy neighbour — slowing all stages together; percentiles then under-budget if treated as independent. Fix capacity/headroom and isolation before per-stage tuning.

**2. When is a partial result unacceptable even if it saves the SLO?**
ACL/permission, money, eligibility and safety checks, and any answer where missing-branch coverage changes the decision. There, wait, fail closed, or refuse with a labelled reason — never silently partial.

**3. Why not hedge the LLM generation call the same way as shard reads?**
Generation is expensive and non-idempotent: duplicate streams cost full tokens, outputs differ, and cancellation may not stop billing/compute. Hedge idempotent reads; for generation use routing, caps and degradation instead.

**4. How do you set the hedge trigger and budget?**
Trigger near the expected p95 of that read so extra load is ~5% by construction, cap hedge rate with a budget/admission control, cancel losers, and disable hedging under distress. Measure net p99 gain per extra request.

**5. p99 improves but answer quality dips only on hard queries. Ship?**
No — per-class floors exist for exactly this. Make depth adaptive so easy queries pay less and hard queries keep depth, or choose a different Pareto point; a global cut that taxes hard queries is the failure mode.

**6. What latency do you promise product: TTFT or total?**
Depends on surface: TTFT/perceived for chat, total for reports, time-to-valid-action for agents. Promise and alert on the clock the user experiences, with p95/p99, not the mean.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Diagnosis: tail segmented by cause, percentile discipline | 25 |
| Fan-out: deadlines, hedged reads, labelled partial fusion | 20 |
| Queueing: headroom, shedding, cancellation, goodput | 20 |
| Outliers: adaptive depth, token budgets, cache keying | 15 |
| Quality proof: per-class floors, canary, cost/success | 20 |

## Closing

I would start by refusing the average: p50 of 800 milliseconds with a p99 of nine seconds means the median path and the tail path are different systems, and users remember the tail. So I trace the slowest one percent stage by stage and segment by cause — fan-out waiting on the slowest branch, queueing near saturation, cache misses, long-context outliers, rerank blow-ups. Then I fix in cause order: per-branch deadlines with labelled partial fusion and hedged idempotent reads, headroom and a degradation ladder for queueing, adaptive rerank depth and token budgets for outliers. Every cut ships behind a labelled quality floor per query class, canaried on tail latency and quality together. The result I promise is a p95 and p99 SLO at a stated cost per successful answer — not a faster average.


## Sources

- Seed post, 2026-12-25 — https://lnkd.in/p/dkXaCXGP (author unverified, do not attribute)
- Drake Talley — https://www.linkedin.com/posts/drake-talley_stop-obsessing-over-average-latency-in-activity-7459845292654452736-IHp9 (author claims unverified)
- Dean & Barroso, "The Tail at Scale" (2013) — https://www.rose-hulman.edu/class/cs/csse576/papers/The%20Tail%20at%20Scale%20_%20February%202013%20_%20Communications%20of%20the%20ACM.htm

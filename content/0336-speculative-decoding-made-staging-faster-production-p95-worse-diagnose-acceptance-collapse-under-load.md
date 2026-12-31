---
title: 'Speculative decoding made staging faster and production p95 worse: diagnose acceptance collapse under load'
group: Latest — Dec 2026 update
order: 336
---

# Speculative decoding made staging faster and production p95 worse: diagnose acceptance collapse under load

> Category: System Design / Inference — speculative decoding diagnosis · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material, and not a reported interview question. Curated-topic provenance only: Rohit Jain's 12-topic AI system-design interview list (https://lnkd.in/p/dAF8E2-j, seed URL not reopened for this page; the author's "taught system design to 30k" claim is an unverified author claim and the post carries a sweetcodey promotion, so it is treated as a promo-bearing listicle, not a primary source). Mechanism and numbers below come from the primary speculative-decoding papers and labelled hypotheticals.

## Prompt

Your team enables speculative decoding for a chat model. In staging — a few concurrent users, short prompts, low temperature — time per output token improves about 2×, so you ship it to production behind continuous batching. Within a day, production p95 end-to-end latency is worse than before, even though average tokens/sec per GPU looks healthy. Diagnose why acceptance appears to collapse under load, separate the causes that are really about acceptance from the ones that only look like it, and design the fix: what you measure, what you change (draft length, batching, routing, quantisation, autoscaling), and the thresholds at which you shrink or disable speculation automatically.

## Angle

The scored core is regime diagnosis, not reciting how speculative decoding works. A strong answer names the two variables staging hid — acceptance rate $\alpha$ on the real traffic mix, and batch size $B$ under continuous batching — shows with arithmetic where the crossover sits, and refuses to average them away. "Tune the draft model" and "add more replicas" both fail without slice-level $\alpha$, a batch-size crossover, and a rollback rule. This question deliberately does not re-teach vLLM serving design or the end-to-end latency budget; it isolates the one lever whose benefit inverts.

## Definitions first

- **Draft model $q$, target model $p$.** A cheap draft proposes $\gamma$ tokens; the target scores all $\gamma$ in one parallel verification pass. Draft token $x$ is accepted with probability $\min(1, p(x)/q(x))$; at the first rejection, one token is resampled from the normalised residual $\text{norm}(\max(0, p-q))$ and the rest of the draft is discarded; if all $\gamma$ are accepted, one bonus token is sampled from $p$. Each target pass therefore emits between $1$ and $\gamma+1$ tokens.
- **Acceptance rate $\alpha$.** Per-token probability a draft token is accepted. For one position, $\alpha = \sum_x \min(p(x), q(x)) = 1 - \text{TV}(p, q)$: acceptance is literally one minus the total-variation distance between draft and target distributions. Anything that moves $p$ or $q$ — traffic mix, temperature, a target update, quantisation — moves $\alpha$.
- **Exactness.** With the rejection-sampling rule above (including the residual resample), output is distributed exactly as target-only sampling at any temperature; greedy decoding reduces to "accept iff draft token equals target argmax". Exact in distribution is not identical tokens to a non-speculative run at temperature $>0$, and "accept if it looks right" heuristics are approximations that do change the distribution. So a quality complaint is a bug or an approximation, not an inherent cost — the inherent cost is wasted compute.
- **Regime.** At batch size 1, decode is memory-bandwidth-bound: verifying $\gamma+1$ positions costs little more than decoding 1, because the weight read dominates. At large batch under continuous batching, decode becomes compute-bound: verification positions compete with real work from other sequences. Speculative decoding spends spare compute to buy latency; under load there is no spare compute.

$$ E[\text{tokens per target pass}] = \sum_{k=0}^{\gamma} \alpha^k = \frac{1-\alpha^{\gamma+1}}{1-\alpha} \qquad \text{speedup} \approx \frac{E[\text{tokens}] \cdot T_{\text{step}}(B)}{T_{\text{verify}}(\gamma+1, B) + \gamma \cdot T_{\text{draft}}(B) + T_{\text{rollback/sched}}} $$

$$ \text{speculation pays iff } E[\text{tokens}] > \frac{T_{\text{verify}}(\gamma+1,B) + \gamma T_{\text{draft}}(B) + T_{\text{overhead}}}{T_{\text{step}}(B)} \qquad \text{wasted verification fraction} = 1 - \frac{E[\text{tokens}]}{\gamma+1} $$

## Diagnosis — five causes that look like one

- **Traffic-mix $\alpha$ collapse (real acceptance loss).** Staging prompts are repetitive, English, low-temperature, short-context — exactly where a small draft tracks the target. Production adds code, maths, multilingual text, long RAG contexts, higher temperature/top-p, and tool-call JSON. $\alpha$ is a property of the slice, not the model pair: report it by task, language, temperature band, context-length band, tenant/tier and output position ($\alpha_1, \alpha_2, \dots$ usually decay along the draft). A single blended $\alpha$ hides the slice that is paying for everyone.
- **Draft–target drift (real acceptance loss).** The target was fine-tuned, swapped to a new checkpoint, given a LoRA adapter per tenant, or quantised (FP8/INT4) after the draft was distilled against the old BF16 target; or the chat template/tokenizer changed. Each shifts $p$ away from $q$ and $\alpha$ falls with no code change in the speculation path. Quantising only the draft is the mirror error: cheaper drafts, lower $\alpha$ — the pair must be evaluated jointly, never one side at a time.
- **Batch-size crossover (not acceptance at all).** Load itself does not change $\alpha$ — the distributions do not know the batch size, apart from minor numerics. What load changes is the denominator: at high $B$, $T_{\text{verify}}(\gamma+1, B)$ approaches $(\gamma+1)$ ordinary decode steps of compute, verification tokens count against the scheduler's batched-token budget and displace prefills and other sequences' decodes, and every rejected token is compute spent producing nothing. The same $\alpha$ that won at $B=4$ loses at $B=48$. Teams misread this as "acceptance collapsed under load" because accepted-tokens-per-GPU-second falls, but per-token $\alpha$ may be unchanged.
- **KV-cache and scheduling pressure.** Draft and target both hold KV state; rejected suffixes are rolled back and their blocks freed, but while alive they occupy pool space, and the draft model's weights plus KV shrink the target's KV pool — fewer concurrent sequences, more preemption/recompute, lower prefix-cache hit rate. A long fixed $\gamma$ also makes each scheduler step chunkier, so a verification burst delays chunked prefills and inflates time-to-first-token (TTFT) for queued requests. Speculation only speeds decode; it does nothing for TTFT, and can hurt it through the scheduler.
- **Measurement and masking.** Staging measured TPOT (time per output token) at low concurrency; production p95 end-to-end is queue wait + prefill + decode × output length, so a TPOT win can coexist with a p95 loss if queueing grew. Averages hide it further: mean tokens/sec rises while the p95 slice (long outputs, hard prompts, low $\alpha$) regresses. Routing and autoscaling mask the signal — the router may send hard/long requests to the speculative pool, and the autoscaler adds replicas on queue depth, changing $B$ per replica mid-experiment, so before/after comparisons are confounded unless $B$, mix and replica count are held or modelled.

## Model solution — key points

- **Decompose before touching knobs.** Split p95 into queue wait, prefill/TTFT and TPOT × output tokens, per slice (task, language, temperature, context band, tier). Instrument per-request: $\alpha$ by draft position, accepted-length histogram, $E[\text{tokens/pass}]$, draft time, verify time, wasted-token fraction, batch size at each step, KV-pool occupancy, preemptions, prefix-cache hit rate. If $\alpha$ per slice is stable but TPOT worsens with $B$, it is the crossover; if $\alpha$ fell in specific slices after a deploy, it is drift or mix.
- **Replay production, vary one regime variable at a time.** Replay sampled production traces (prompts, sampling params, arrival pattern) in staging across a factorial grid: speculation on/off × batch cap × $\gamma \in \{0, 2, 5, 8\}$ × quantisation on/off × draft version. The deliverable is two curves per slice — speedup vs $B$ and speedup vs $\alpha$ — and the crossover batch size $B^*$ where speedup crosses 1. No curve, no ship decision.
- **Make $\gamma$ adaptive and tier-aware.** Enable full speculation on the latency tier at low concurrency; shrink $\gamma$ as running batch grows; disable above $B^*$ or on the throughput tier where continuous batching already saturates compute. Per-slice $\gamma$ (or draft-confidence-based early stop) for slices with proven low $\alpha$. This is a scheduler policy with measured thresholds, not a global flag.
- **Fix the pair, not just the length.** Re-distill or retrain the draft on production-distribution outputs of the current (quantised, adapted) target; consider head-based drafters (EAGLE/Medusa-style) or n-gram/prompt-lookup drafting for repetitive/extractive workloads where they beat a separate draft model and share the target's KV. Re-measure $\alpha$ after every target, template, adapter or quantisation change — put $\alpha$ regression in the model-release gate.
- **Protect the shared resources.** Budget draft weights + draft/target KV explicitly in the capacity equation (max concurrent sequences falls — recompute it, do not discover it via preemptions); cap verification tokens in the batched-token budget so speculation cannot starve prefill; keep admission control and queue timeouts so p95 is bounded by shedding, not by hope.
- **Route and scale on the right signals.** Route predictable, low-temperature, latency-sensitive traffic to speculative replicas and hard/high-temperature/throughput traffic to plain continuous-batching replicas — or one pool with the adaptive policy, if splitting wastes capacity. Autoscale on queue depth, running sequences, KV occupancy and TPOT/TTFT SLO burn, not GPU utilisation (which saturates early and cannot distinguish medium load from overload); remember cold-start lag means autoscaling cannot rescue a spike shorter than replica warm-up, so headroom and load shedding are part of the answer.
- **Pre-register rollback thresholds.** Automatic guardrail, evaluated per slice over a rolling window: if measured speedup $< 1.1\times$, or $\alpha$ below the break-even $\alpha^*$ implied by current $\gamma$ and cost ratio, or p95 TPOT regresses $>5\%$ versus the non-speculative control, then shrink $\gamma$ one step, and disable speculation for that slice/tier if it persists. A canary with a non-speculative control arm stays in production permanently; speculation is a privilege the traffic mix re-earns continuously.

## Diagram

```text
Staging: B=4, alpha=0.82, gamma=5 -> E[tokens/pass]=3.9 -> TPOT win
Production: mix shift + drift -> alpha=0.45 in hard slices
            continuous batching -> B=48, compute-bound verify
            E[tokens/pass]=1.8 but verify costs ~2.6 steps
            -> wasted verification -> queue + TPOT -> p95 worse
Diagnose: slice alpha by task/lang/temp/context + speedup vs B curve
Fix: adaptive gamma, disable above B*, latency tier only,
     re-distill draft vs current quantised target, KV budget,
     route hard traffic away, autoscale on queue/TPOT not GPU util
Guardrail: speedup < 1.1x or alpha < alpha* -> shrink gamma -> off
```

## Worked example

Hypothetical, labelled. Staging: $B=4$, $\alpha=0.82$, $\gamma=5$, so $E[\text{tokens/pass}] = (1-0.82^6)/(1-0.82) \approx 3.87$. Verification of 6 positions at low batch costs about $1.3\times$ one decode step (memory-bound), draft steps add $5 \times 0.06 = 0.30$, overhead $0.05$: speedup $\approx 3.87 / 1.65 \approx 2.3\times$ on TPOT — the staging headline. Production peak: hard slices (code, multilingual, temperature 0.9, long RAG context, target now FP8-quantised, draft distilled pre-quantisation) measure $\alpha=0.45$, so $E[\text{tokens/pass}] = (1-0.45^6)/(1-0.45) \approx 1.80$ of 6 verified positions — 70% of verification compute wasted. At $B=48$ the verify pass is compute-bound and measures $2.6\times$ a plain decode step, plus $0.5$ for draft and rollback: speedup $\approx 1.80 / 3.1 \approx 0.58\times$, i.e. TPOT about 70% worse on those slices, and the extra compute lengthens the queue for everyone, so p95 end-to-end regresses even though blended mean tokens/sec (dominated by easy slices) still looks fine. Fix applied: speculation kept on the latency tier with $\gamma$ adapted 5 → 2 → 0 as $B$ crosses measured $B^* \approx 24$; hard slices routed to non-speculative replicas; draft re-distilled against the FP8 target, recovering $\alpha$ to $0.68$ on code slices in replay; guardrail auto-disables per slice below $1.1\times$ measured speedup. Result in replay: p95 TPOT back under the pre-speculation baseline at peak, staging-style win retained off-peak.

## Alternates

- **Bigger/better draft model only:** raises $\alpha$ but also draft cost and KV footprint, and does nothing about the batch-size crossover — at compute saturation even $\alpha=0.8$ can lose if $\gamma$ is long. Acceptable only with the speedup-vs-$B$ curve proving headroom.
- **Disable speculation everywhere:** safe, and correct for a pure throughput tier, but throws away a real 2× TPOT win for low-concurrency latency-sensitive traffic. The tiered/adaptive policy dominates it unless operational simplicity is explicitly worth more than the latency.

## Traps

- Blaming load for changing $\alpha$: load changes the cost denominator and the traffic mix; per-slice $\alpha$ must be shown, not assumed.
- Reporting blended $\alpha$ or mean tokens/sec while the p95 slice regresses — averages are where this failure hides.
- Fixed global $\gamma$ across tiers and batch sizes; the optimum $\gamma$ shrinks as $B$ grows and as $\alpha$ falls.
- Quantising target or draft independently and never re-measuring $\alpha$; drift after fine-tune/adapter/template changes is the same trap.
- Claiming speculation trades quality for speed (it is exact with proper rejection sampling) — or shipping an approximate acceptance rule and discovering the quality cost later.
- Autoscaling on GPU utilisation, or adding replicas to mask a per-replica regression, without a non-speculative control arm.

## Follow-ups

- $\alpha$ is 0.85 but p95 still worsens at peak. What else do you check? — Pointer: batch-size crossover, verification tokens displacing prefill in the batched-token budget, KV-pool shrinkage and preemptions, queue-wait share of p95.
- Temperature rises from 0.2 to 1.0 for a new feature. What happens to $\alpha$ and $\gamma^*$? — Pointer: flatter $p$ raises TV distance to a peaked draft, $\alpha$ falls, optimal $\gamma$ shrinks; exactness still holds.
- The draft is 10× cheaper but $\alpha$ drops 0.8 → 0.6. Ship it? — Pointer: compare $E[\text{tokens}]$ against $1+\gamma c$ break-even at production $B$, not staging $B$; include KV footprint.
- How do you prove the fix worked and stays working? — Pointer: permanent non-speculative control arm, per-slice speedup and $\alpha$ dashboards, release gate on target/quant/template changes, auto-shrink guardrail.
- A tenant's LoRA adapter halves $\alpha$ for their traffic only. Design the response. — Pointer: per-adapter $\alpha$ telemetry, slice-level disable, adapter-specific draft or head-based drafter, fairness so one tenant's wasted verification does not tax others.
- When is n-gram/prompt-lookup drafting better than a draft model? — Pointer: repetitive/extractive/RAG-copy workloads, zero extra weights/KV, but collapses on novel generation; measure per slice.

## Rubric (/100)

- Regime framing: $\alpha$ by slice and batch-size crossover named as the two hidden variables: 25
- Correct maths: $E[\text{tokens/pass}]$, speedup denominator, break-even $\alpha^*$/$B^*$, wasted-verification fraction: 20
- Diagnosis plan: p95 decomposition, per-position $\alpha$, production replay factorial grid, control arm: 20
- Fix: adaptive $\gamma$/tier policy, draft–target pair repair incl. quantisation drift, KV/scheduler budgets: 20
- Guardrails: routing/autoscaling signals, pre-registered shrink/disable thresholds, exactness stated correctly: 15

## Closing

Speculative decoding is not faster or slower in general; it is faster in a regime — high $\alpha$, low batch, spare compute — and production moved the workload out of that regime while staging kept certifying the old one. Measure $\alpha$ where the traffic actually is, find the batch size where verification stops being free, and let a guardrail, not a launch decision, decide slice by slice whether speculation is earning its compute.

## Sources

- Curated-topic provenance: Rohit Jain, 12 AI system-design interview topics, https://lnkd.in/p/dAF8E2-j — seed not reopened for this page; "taught system design to 30k" is an unverified author claim and the post carries a sweetcodey promotion; topic list only, no wording or claims reused.
- Primary: Leviathan, Kalman & Matias, Fast Inference from Transformers via Speculative Decoding (ICML 2023). https://arxiv.org/abs/2211.17192
- Primary: Chen et al., Accelerating Large Language Model Decoding with Speculative Sampling. https://arxiv.org/abs/2302.01318
- Primary: Kwon et al., Efficient Memory Management for Large Language Model Serving with PagedAttention (SOSP 2023) — KV-pool and continuous-batching context. https://arxiv.org/abs/2309.06180
- Nearest existing: [vLLM serving design](0054-vllm-serving-design.html), [LLM inference system for a 70B model within a 2-second target](0159-llm-inference-system-for-a-70b-model-within-a-2-second-target.html), [First token takes 3.5 seconds — fix AI latency as a PM](0151-first-token-takes-3-5-seconds-fix-ai-latency-as-a-pm.html), [Multi-tenant RAG under latency and cost targets](0033-multi-tenant-rag-under-latency-and-cost-targets.html)

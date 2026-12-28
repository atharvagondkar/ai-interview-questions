---
title: vLLM serving design
group: AI Engineering
order: 54
---
# vLLM serving design

> Category: Inference / vLLM · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design LLM serving with vLLM: PagedAttention, continuous batching, prefix caching, capacity planning.

## Solution

### Points

- PagedAttention: KV cache in blocks, near-zero fragmentation, sharing for common prefixes (system prompts).
- Capacity: weights + KV per token × context × concurrency; compute max concurrent sequences from HBM budget.
- Tuning: max_num_seqs, chunked prefill, speculative decoding, quantisation (AWQ/FP8) with quality eval per option.
- Ops: autoscaling on queue depth + TTFT, model rollout canary, GPU failure draining.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is KV-cache memory is the concurrency limit.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical: 8B bf16 weights 16GB on 80GB GPU → ~60GB for KV. At ~128KB/token (GQA) → ~470k tokens ≈ 57 concurrent 8k-context requests. Concurrency is a memory equation, not a hope.

## Diagram

```text
Requests -> [vLLM scheduler: continuous batching]
        |
        v
[Prefill -> decode; chunked prefill]
        |
        v
[PagedAttention: KV cache in blocks, near-zero
 fragmentation; prefix sharing for system prompts]
        |
Capacity: weights + KV/token x context x concurrency
  -> max concurrent sequences from HBM budget
Tuning: max_num_seqs, speculative decoding,
  AWQ/FP8 quantisation (quality eval each)
Ops: autoscale on queue + TTFT; canary; drain failures
```

## Deep dive — derivations, edge cases and decision rules

PagedAttention's insight is to manage KV cache like virtual memory: split each sequence's cache into fixed-size blocks (commonly 16 tokens), allocate physical blocks on demand from a pool, and keep a per-sequence block table mapping logical to physical blocks. Contiguous allocation wastes memory two ways — internal fragmentation from reserving max length up front, and external fragmentation from variable-sized holes — and the vLLM paper reports only 20–40% of KV memory actually holding tokens under prior systems. With paging, waste is bounded by one partially-filled block per sequence: at most 15 tokens per sequence, so utilisation rises above ~96% for typical lengths. Capacity planning then becomes arithmetic. KV bytes per token:

$$2\ (\text{K and V}) \times L_{\text{layers}} \times n_{\text{kv heads}} \times d_{\text{head}} \times \text{bytes}$$ For a hypothetical 8B-class model with 32 layers, 8 KV heads (GQA), head dim 128, FP16: $2 \times 32 \times 8 \times 128 \times 2 = 131{,}072$ bytes $\approx$ 128 KB/token. On an 80 GB GPU with 16 GB weights and ~4 GB runtime/activations, the KV pool is ~60 GB, holding $60\ \text{GB} / 128\ \text{KB} \approx 480{,}000$ tokens. Max concurrency is then pool tokens divided by mean sequence length in flight — and this, not compute, is usually the binding constraint, which is the sentence the interviewer is listening for. Prefix caching hashes each full block's tokens (chained with prior blocks) so sequences sharing a system prompt or document prefix share physical blocks copy-on-write; the saving is prefill compute and pool space proportional to shared prefix length. When the pool fills, the scheduler preempts: either recompute (discard blocks, re-prefill later — cheap when prompts are short) or swap to CPU memory (cheap when sequences are long and PCIe bandwidth suffices); choose by comparing re-prefill FLOPs against swap bytes.

**Hypothetical sensitivity analysis.** Using the numbers above: mean in-flight length 2,000 tokens gives concurrency $\approx 480{,}000/2{,}000 = 240$ sequences; if a product change doubles mean context to 4,000 (longer RAG stuffing), concurrency halves to 120 and throughput roughly halves at fixed step time — context length is a capacity decision, not just a quality one. FP8 KV cache halves bytes/token to 64 KB, doubling pool tokens to ~960k and concurrency back to 240, at a small quality risk that must be eval'd per task. Prefix caching sensitivity: if every request shares a 1,000-token system prompt and mean total length is 2,000, caching saves half the prefill tokens; but if the shared prefix is 200 tokens of a 4,000-token prompt, saving is 5% — measure prefix hit rate before tuning around it. Crossover for speculative decoding: it wins when batch size is small (bandwidth-bound, spare compute to verify drafts) and loses its edge as concurrency saturates compute; enable it for latency-tier deployments, disable or shrink draft length for throughput-tier. Quantised weights (AWQ/FP8) free HBM for KV pool — halving 16 GB weights to 8 GB adds ~60k pool tokens (~12% concurrency) — sometimes worth more than the speed gain itself.

**Edge cases and probes.** "Set max_num_seqs to 1024" — meaningless if KV pool supports 240; the scheduler will queue or preempt, and preemption thrash (repeated recompute of the same sequences) can collapse goodput, so cap sequences near the memory-derived number and shed load at the gateway instead. Long-tail contexts: one 100k-token request consumes the pool of fifty 2k requests; per-tenant context caps and separate pools/queues for long-context traffic prevent starvation. Prefix cache is a side channel: timing differences reveal whether a prefix was cached, a real concern in multi-tenant settings — mitigate with per-tenant cache namespacing if threat model demands. Chunked prefill tuning trades TTFT against inter-token latency; state which SLO you are optimising. Autoscaling signals: queue depth and TTFT, not GPU utilisation, which sits near 100% in any healthy continuous-batching system and tells you nothing. Model rollout: drain sequences (stop admitting, let in-flight finish) rather than killing, since KV state is not portable across model versions.

**Decision rules.** Size deployments from the KV equation: pool tokens $\geq$ target concurrency $\times$ p95 in-flight length, with 20% headroom for fragmentation and bursts. Enable prefix caching when measured shared-prefix fraction exceeds ~15% of prompt tokens; namespace it per tenant if cross-tenant timing leakage matters. Adopt FP8 KV or weight quantisation only after task evals show no slice regressing beyond a pre-set delta (e.g. 0.5 points), and bank the freed memory as concurrency. Set max_num_batched_tokens to bound decode stall (smaller for latency tier, larger for throughput tier) and max_num_seqs near the memory bound. Alert on preemption rate above ~1% of sequences and on queue-wait p95, not on GPU utilisation.

### Sources

- Kwon et al., Efficient Memory Management for Large Language Model Serving with PagedAttention: https://arxiv.org/abs/2309.06180
- vLLM documentation, Performance and Tuning: https://docs.vllm.ai/en/v0.4.2/models/performance.html

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

KV-cache memory is the concurrency limit

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: PagedAttention: KV cache in blocks, near-zero fragmentation, sharing for common prefixes (system prompts). Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to KV-cache memory is the concurrency limit; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Capacity: weights + KV per token × context × concurrency; compute max concurrent sequences from HBM budget. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Tuning: max_num_seqs, chunked prefill, speculative decoding, quantisation (AWQ/FP8) with quality eval per option. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on KV-cache memory is the concurrency limit.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “vLLM serving design”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is KV-cache memory is the concurrency limit. I would start by pagedAttention: KV cache in blocks, near-zero fragmentation, sharing for common prefixes (system prompts). I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

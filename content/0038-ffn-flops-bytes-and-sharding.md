---
title: FFN FLOPs, bytes and sharding
group: AI Engineering
order: 38
---
# FFN FLOPs, bytes and sharding

> Category: Model internals / maths · Difficulty: very hard · Company: Anthropic · Status: single report · Sourcename: DEV / LLM Dojo — what OpenAI, Anthropic, Mistral and Meta ask

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Estimate an FFN layer's FLOPs, parameter and activation bytes, and communication from sharding it. Which limit binds: compute, HBM or network?

## Solution

### Points

- FFN: two matmuls; params ≈ 2·d_model·d_ff (SwiGLU ≈ 3 matrices); FLOPs/token ≈ 2×params for forward.
- Bytes: weights params×2 (bf16), activations batch×seq×d_ff×2; decode is weight-bandwidth bound, prefill compute bound.
- Sharding (tensor parallel): all-reduce per layer; comm volume ≈ batch×seq×d_model×2×(n−1)/n per collective — compare vs NVLink/IB bandwidth.
- Conclusion structure: compute arithmetic intensity, compare to machine balance; state regime (batch size) where answer flips.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is roofline reasoning with units.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical: d=4096, d_ff=11008, SwiGLU params≈3·4096·11008≈135M/layer, bf16≈270MB. Decode batch=1 reads 270MB/token/layer from HBM — bandwidth-bound; batch=64 amortises weights, compute starts to bind.

## Diagram

```text
x [batch,seq,d_model] -> matmul W1 -> act [..,d_ff]
                      -> matmul W2 -> out [..,d_model]
Params ~ 2*d_model*d_ff (SwiGLU: 3 matrices)
FLOPs/token ~ 2 x params (forward)
Weight bytes = params x 2 (bf16)
Activation bytes = batch*seq*d_ff*2
Tensor-parallel shard -> all-reduce per layer
  comm ~ batch*seq*d_model*2*(n-1)/n
Decode: HBM-bound. Prefill: compute-bound. Compare
arithmetic intensity vs machine balance; batch flips it.
```

## Deep dive — derivations, edge cases and decision rules

Count from the matmul. An FFN with model width $d$ and hidden width $d_{ff}$ has, in the classic two-matrix form, $P=2dd_{ff}$ parameters; SwiGLU uses three matrices (gate, up, down), so $P=3dd_{ff}$ with a correspondingly smaller $d_{ff}$ for the same budget. Forward FLOPs per token are about $2P$ — one multiply and one add per parameter — and training forward-plus-backward is roughly $6P$ per token, since backward costs about twice forward. The roofline question compares arithmetic intensity $I$, FLOPs per byte moved, against machine balance $B^*$, peak FLOPs divided by HBM bandwidth. In decode with batch $B_{tok}$ tokens, weights are read once and reused across the batch, so bytes $\approx2P$ (bf16) while FLOPs $\approx2PB_{tok}$, giving

$$
I = \frac{2PB_{tok}}{2P} = B_{tok}\ \text{FLOP/byte}
$$

which is the cleanest derivation in this whole interview: decode intensity equals batch size. A hypothetical accelerator at 900 TFLOP/s and 3 TB/s has balance $B^*=300$ FLOP/byte, so decode stays HBM-bound until batch approaches a few hundred tokens — far beyond typical latency-sensitive batching. Prefill, processing thousands of prompt tokens at once, sits on the compute side of the same line. Sharding adds a third roof: tensor-parallel FFN splits the hidden dimension, each rank computes a partial output, and an all-reduce of size $B_{tok}d$ elements per layer restores the full vector; ring all-reduce moves about $2\frac{n-1}{n}B_{tok}d\cdot2$ bytes per rank, which must be compared against interconnect, not HBM, bandwidth.

**Hypothetical sensitivity example.** Take, hypothetically, $d=4096$, $d_{ff}=11008$, SwiGLU: $P=3\cdot4096\cdot11008\approx135$M parameters, 270 MB in bf16 per layer. Decode at batch 1 reads 270 MB to do 270 MFLOPs; at 3 TB/s that is $90\ \mu$s of memory time versus $0.3\ \mu$s of compute at 900 TFLOP/s — memory-bound by a factor of 300, exactly the balance ratio. At batch 64, weight reads amortise to about 4.2 MB per token while activations grow: the $d_{ff}$ intermediate is $64\cdot11008\cdot2\approx1.4$ MB per matrix output, still small beside weights, and intensity $I=64$ remains below $B^*=300$. Crossover to compute-bound needs batch near 300 tokens, at which point activation traffic and the all-reduce term, $2\cdot\frac{7}{8}\cdot300\cdot4096\cdot2\approx4.3$ MB per layer over, say, 400 GB/s effective NVLink, costs about $11\ \mu$s — comparable to the $90\ \mu$s weight read shared across the batch, so sharding overhead becomes visible precisely when batching finally fixes the HBM problem.

Probes: "Why not shard the FFN by rows instead?" — column-parallel then row-parallel is the standard pairing precisely so only one all-reduce per block is needed; other splits add collectives. "Does quantising weights to fp8 change the regime?" — it halves bytes, doubling intensity to $2B_{tok}$, moving the crossover batch to about 150, but adds dequantisation work. "Where do activations bind?" — in training with large micro-batches and no checkpointing, saved $d_{ff}$ activations across layers can exceed weight bytes; that is an activation-memory, not bandwidth, wall. "Is $2P$ FLOPs exact?" — it ignores biases, norms, attention and the elementwise gate, all small beside the matmuls at these widths; state the approximation.

Decision rules: if decode batch is far below machine balance, then optimise bytes — quantisation, GQA-style parameter cuts, kernel fusion — not FLOPs. If prefill dominates latency, then chunked prefill and compute utilisation matter more than weight size. If all-reduce time exceeds roughly 10% of layer time, then reduce tensor-parallel degree or keep the FFN on fewer ranks. If activation memory, not weights, caps micro-batch, then enable activation checkpointing and accept the roughly one-third extra forward compute. If someone quotes peak TFLOP/s for a decode workload, then ask for achieved bytes per second instead.

Do not forget the elementwise work between the matmuls: the SwiGLU gate multiplies two $d_{ff}$-wide activations, and if that intermediate spills to HBM instead of staying in SRAM or registers, it adds traffic proportional to $B_{tok}d_{ff}$ that naive FLOP counting misses entirely. Kernel fusion of gate, activation and down-projection input is therefore a bandwidth optimisation disguised as an implementation detail.

### Sources

- [Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism](https://arxiv.org/abs/1909.08053)
- [Efficiently Scaling Transformer Inference](https://arxiv.org/abs/2211.05102)

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

roofline reasoning with units

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around roofline reasoning with units: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: FFN: two matmuls; params ≈ 2·d_model·d_ff (SwiGLU ≈ 3 matrices); FLOPs/token ≈ 2×params for forward. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to roofline reasoning with units; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Bytes: weights params×2 (bf16), activations batch×seq×d_ff×2; decode is weight-bandwidth bound, prefill compute bound. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on roofline reasoning with units.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “FFN FLOPs, bytes and sharding”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is roofline reasoning with units. I would start by fFN: two matmuls; params ≈ 2·d_model·d_ff (SwiGLU ≈ 3 matrices); FLOPs/token ≈ 2×params for forward. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

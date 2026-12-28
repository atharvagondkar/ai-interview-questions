---
title: Batched multi-head attention with causal mask
group: AI Engineering
order: 42
---
# Batched multi-head attention with causal mask

> Category: Coding / model internals · Difficulty: medium · Company: Mistral AI / Google (reported across) · Status: multi-source reported · Sourcename: DEV / LLM Dojo — what OpenAI, Anthropic, Mistral and Meta ask

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Implement batched multi-head self-attention with a causal mask from scratch. Shapes, scaling, padding.

## Solution

### Points

- Shapes: Q,K,V [batch, heads, seq, head_dim]; scores = QK^T/√d_k [batch, heads, seq, seq].
- Causal mask: upper triangle = -inf before softmax; combine with padding mask for batched variable lengths.
- Output concat heads → output projection; verify against a reference implementation on random small inputs.
- Complexity O(seq²·d) memory for scores — mention flash attention as the production answer, not hand-rolled.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is shape discipline and mask correctness.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
X -> Q,K,V  [batch, heads, seq, head_dim]
        |
        v
Scores = Q K^T / sqrt(d_k)  [batch, heads, seq, seq]
        |
        v
+ causal mask (upper triangle = -inf)
+ padding mask (variable lengths) -> softmax
        |
        v
Weights x V -> concat heads -> output projection
Verify vs reference; scores memory O(seq^2 * d)
Production: flash attention, not hand-rolled
```

## Deep dive — derivations, edge cases and decision rules

Start from shapes and let them dictate the code: $X$ is $[B,T,d_{model}]$, projections give $Q,K,V$ each $[B,T,H d_h]$, reshaped and transposed to $[B,H,T,d_h]$. Scores $S=QK^\top/\sqrt{d_h}$ are $[B,H,T,T]$; softmax over the last axis; output $SV$ is $[B,H,T,d_h]$, concatenated back to $[B,T,H d_h]$ and passed through the output projection. The FLOP count follows: $QK^\top$ costs $2BH T^2 d_h=2BT^2d_{model}$ and $SV$ the same again, so attention mixing is $4BT^2d_{model}$ FLOPs, while the four projections cost $8BTd_{model}^2$. Their ratio is $T/(2d_{model})$: attention dominates compute only when sequence length exceeds about twice the model width, a crossover worth deriving because it tells you when long-context optimisation matters versus projection efficiency. Memory is the sharper constraint — materialising $S$ costs $BHT^2$ elements, quadratic in $T$, which is precisely what FlashAttention avoids by tiling and recomputing softmax statistics online rather than storing the matrix. The causal mask adds $-\infty$ (in practice a large negative number, or a boolean mask before softmax) to positions $j>i$; combining with a padding mask means a key position is visible only if it is both not future and not padding, an AND of conditions candidates often OR by mistake. Fully masked rows — a padding query position attending to nothing — produce NaN under softmax; either zero those outputs afterwards or ensure at least the diagonal is visible and discard padding outputs.

$$
\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\!\left(\frac{QK^\top}{\sqrt{d_h}}+M\right)V, \qquad M_{ij}=-\infty\ \text{for } j>i
$$

**Hypothetical sensitivity example.** Suppose, hypothetically, $B=8$, $H=32$, $d_{model}=4096$ ($d_h=128$), bf16. At $T=4096$, scores hold $8\cdot32\cdot4096^2\approx4.3\times10^9$ elements, about 8.6 GB for one layer's score matrix if materialised — already untenable as a transient. At $T=1024$ it is $2.7\times10^8$ elements, roughly 0.54 GB, merely wasteful. Compute crossover: mixing FLOPs $4BT^2d$ versus projections $8BTd^2$ are equal at $T=2d=8192$; below that, projections dominate arithmetic even while scores dominate memory. So the sensitivity story splits: memory forces FlashAttention-style tiling from a few thousand tokens, but FLOP optimisation should target projections until context approaches $2d_{model}$. Padding waste compounds this: a batch padded from mean length 600 to max 4096 does nearly seven times the necessary projection work, which is why packing or length-grouped batching beats micro-optimising the mask.

Probes: "Why scale by $\sqrt{d_h}$ and not $\sqrt{d_{model}}$?" — because each head's dot product sums $d_h$ terms; variance grows with the head dimension actually summed. "Softmax in fp16?" — upcast scores to fp32 for the softmax, a standard stability move, especially with large negative mask values. "Cross-attention instead?" — $Q$ length and $K,V$ length differ, scores become $[B,H,T_q,T_k]$, and there is no causal mask, only padding. "Grouped-query attention?" — fewer KV heads than query heads; broadcast or repeat KV heads to match, and the score shape is unchanged. "Verify correctness" — compare against a naive loop over positions for tiny $B,H,T$, and check row sums of attention weights equal one and future weights are exactly zero.

Decision rules: if $T$ is beyond a few thousand, then do not materialise scores; use a fused attention kernel. If batches contain padding, then combine masks with AND logic and zero padding outputs explicitly. If a row can be fully masked, then guard the softmax rather than debugging NaNs downstream. If $T<2d_{model}$, then profile projections before attention when chasing FLOPs. If implementing by hand for an interview, then state shapes at every line — most bugs are transpose errors wearing a mask costume.

Mention dropout placement if the reference implementation has it: dropout on attention weights after softmax breaks row sums during training by design and must be disabled in eval, another classic source of mismatch when comparing against a framework module. Matching a reference means matching its training-mode behaviour too, not only its maths.

### Sources

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness](https://arxiv.org/abs/2205.14135)

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

shape discipline and mask correctness

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Causal mask: upper triangle = -inf before softmax; combine with padding mask for batched variable lengths. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Output concat heads → output projection; verify against a reference implementation on random small inputs. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around shape discipline and mask correctness: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Shapes: Q,K,V [batch, heads, seq, head_dim]; scores = QK^T/√d_k [batch, heads, seq, seq]. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on shape discipline and mask correctness.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Batched multi-head attention with causal mask”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is shape discipline and mask correctness. I would start by shapes: Q,K,V [batch, heads, seq, head_dim]; scores = QK^T/√d_k [batch, heads, seq, seq]. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

---
title: Fix the transformer, add a KV cache
group: AI Engineering
order: 36
---
# Fix the transformer, add a KV cache

> Category: Model internals / coding · Difficulty: hard · Company: OpenAI · Status: single report · Sourcename: DEV / LLM Dojo — what OpenAI, Anthropic, Mistral and Meta ask

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Here is a small transformer with a few bugs. Fix them, then add a KV cache for decoding. Talk through what you check.

## Solution

### Points

- Likely bugs: causal mask direction/off-by-one, missing 1/√d_k scaling, softmax over wrong axis, position embedding misuse, dropout/eval mode.
- KV cache: store K,V per layer/head; decode step computes only new token's Q,K,V; append and attend over cache.
- Correctness tests: cached vs uncached logits must match token-for-token on greedy decode; test batch/padding edge cases.
- Memory: cache size = 2·layers·kv_heads·head_dim·seq·batch·bytes — state it and its concurrency implication.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is attention masking, scaling, cache correctness.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Prefill: tokens -> Q,K,V per layer/head
                        |
                        v
                 [KV cache stored]
                        |
Decode step: new token only -> its Q,K,V appended
                        |
                        v
        Attend Q over full cached K,V -> next token
Checks: causal mask, 1/sqrt(d_k), softmax axis,
        cached vs uncached greedy logits identical
Cache bytes = 2*layers*kv_heads*head_dim*seq*batch*bytes
```

## Deep dive — derivations, edge cases and decision rules

The $1/\sqrt{d_k}$ scale exists because of variance growth. If query and key components are roughly independent with unit variance, each product $q_i k_i$ has variance near 1, so the dot product over $d_k$ dimensions has variance $d_k$ and standard deviation $\sqrt{d_k}$. Unscaled, logits grow with head dimension, softmax saturates toward one-hot, and gradients through the saturated softmax vanish — the model stops learning which keys to attend to. Dividing by $\sqrt{d_k}$ restores unit-variance logits at initialisation, which is a derivation worth doing on the whiteboard rather than reciting. The KV cache changes decode complexity: without it, generating token $t$ recomputes keys and values for all $t$ previous positions in every layer, so total work over $T$ tokens is $O(T^2)$ projections; with the cache, each step projects only the new token and attends over $t$ cached keys, making projections $O(T)$ overall while attention reads remain $O(T^2)$ in aggregate but with a tiny constant per step. The price is memory, per sequence:

$$
\text{KV bytes} = 2 \cdot L \cdot H_{kv} \cdot d_{head} \cdot T \cdot B \cdot \text{bytes per element}
$$

with the factor 2 for keys and values. Grouped-query attention attacks exactly the $H_{kv}$ term, which is why it exists: it shrinks cache bytes and the bandwidth spent reading them every decode step, at a small quality cost. Note also what is not cached: queries (only the current one is needed) and MLP activations (position-wise, no cross-token reuse).

**Hypothetical sensitivity example.** Suppose, hypothetically, $L=32$ layers, $H_{kv}=8$, $d_{head}=128$, bf16 storage. Bytes per token per sequence are $2\cdot32\cdot8\cdot128\cdot2=131{,}072$, i.e. 128 KiB. At $T=8{,}192$ that is about 1 GiB per sequence; a batch of 32 needs roughly 32 GiB of cache alone, before weights. Halving $H_{kv}$ to 4 halves it to 16 GiB, while switching the cache to fp8 also halves it but risks accuracy on outlier keys. The crossover for concurrency: on a hypothetical 80 GB card holding 16 GB of weights, about 64 GB remains, so cache capacity caps batch near $64/1=64$ sequences at 8k context but only 16 at 32k — context length and concurrency trade off linearly, and whichever the product promises more of must be paid for in $H_{kv}$, precision, or paging.

Bug-hunting probes: mask applied after softmax (future tokens leak, rows no longer sum to one over allowed positions); mask value $-10^4$ in fp16 overflowing to $-\infty$ is fine, but a fully masked row (padding-only query) gives NaNs — guard it; position ids not offset by cache length during decode, so RoPE rotates the new token as if it were position zero; cache stored before versus after RoPE is applied to keys, which must match training; dropout left on in eval, making cached-versus-uncached comparisons flaky rather than wrong. The decisive test remains greedy equivalence: cached and uncached logits should match to floating-point tolerance at every step, and the first diverging step localises the bug. If asked about beam search, note the cache must be reordered or copied per beam hypothesis, which is where naive implementations corrupt state.

Decision rules: if cached and uncached logits diverge, then bisect by layer and step before touching the mask logic again. If cache bytes at target context exceed roughly half of free HBM, then reduce $H_{kv}$ via GQA, quantise the cache, or page it — in that order of quality risk. If a row can be fully masked, then add an explicit guard rather than relying on softmax behaviour. If decode is bandwidth-bound, then cache layout and head count matter more than FLOPs. If positions use RoPE, then cache keys after rotation and pass absolute position ids, always.

A useful diagnostic while debugging is attention entropy per head: a head whose weights collapse onto the first token or spread uniformly over padding usually marks a mask or position bug rather than learned behaviour, especially in a small model. Checking this on a fixed batch before and after each fix turns vague suspicion into a measurable signal.

### Sources

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

attention masking, scaling, cache correctness

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Correctness tests: cached vs uncached logits must match token-for-token on greedy decode; test batch/padding edge cases. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around attention masking, scaling, cache correctness: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Likely bugs: causal mask direction/off-by-one, missing 1/√d_k scaling, softmax over wrong axis, position embedding misuse, dropout/eval mode. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to attention masking, scaling, cache correctness; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on attention masking, scaling, cache correctness.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Fix the transformer, add a KV cache”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is attention masking, scaling, cache correctness. I would start by likely bugs: causal mask direction/off-by-one, missing 1/√d_k scaling, softmax over wrong axis, position embedding misuse, dropout/eval mode. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

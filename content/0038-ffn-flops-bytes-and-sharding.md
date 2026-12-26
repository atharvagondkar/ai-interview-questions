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

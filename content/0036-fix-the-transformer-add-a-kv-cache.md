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

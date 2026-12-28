---
title: FSDP / ZeRO sharding trade-offs
group: AI Engineering
order: 44
---
# FSDP / ZeRO sharding trade-offs

> Category: Training infra · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Explain FSDP/ZeRO stages: what is sharded, what communication is added, when does it hurt?

## Solution

### Points

- ZeRO-1 shard optimiser states, -2 + gradients, -3/FSDP + parameters; memory per GPU falls ~linearly with world size for sharded parts.
- Cost: all-gather parameters before use, reduce-scatter gradients — comm volume grows; overlap with compute hides much of it.
- Hurts when: small model (fits anyway), slow interconnect, tiny batch — communication-bound regime.
- Mixed precision + activation checkpointing interact; state total memory budget: params+grads+optimiser+activations.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is memory vs communication trade-off.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Memory per GPU: params + grads + optimiser + activations
        |
ZeRO-1: shard optimiser states
ZeRO-2: + shard gradients
ZeRO-3 / FSDP: + shard parameters
        |
        v
Forward/backward: all-gather params before use,
reduce-scatter gradients; overlap hides much cost
        |
        v
Hurts: small model, slow interconnect, tiny batch
       (communication-bound regime)
```

## Deep dive — derivations, edge cases and decision rules

Derive the memory from Adam. Per parameter in mixed-precision training you typically hold: bf16 weight (2 bytes), bf16 gradient (2), fp32 master weight (4), and two fp32 Adam moments (8) — about 16 bytes per parameter before activations. A 7B model therefore needs roughly 112 GB of state, which no single 80 GB card holds; that arithmetic, not preference, forces sharding. ZeRO stages partition this state across $N$ data-parallel ranks. ZeRO-1 shards optimiser states (the 12 fp32 bytes: master weight plus moments, in the classic accounting), ZeRO-2 also shards gradients, ZeRO-3/FSDP also shards the bf16 parameters themselves, so per-rank state falls toward $16P/N$ bytes. The communication bill: ZeRO-1 and -2 keep a reduce-scatter or all-reduce of gradients, about $2P$ bytes moved per step in bf16 terms scaled by $\frac{N-1}{N}$; ZeRO-3 adds all-gathers of parameters before forward and again before backward, roughly $2\times2P$ bytes, plus the gradient reduce-scatter — of order three times the gradient-only traffic, though prefetching and overlap with compute hide much of it when layers are large. The trade is therefore memory divided by $N$ against extra collectives whose cost depends on interconnect bandwidth relative to step compute time. FSDP's unit of sharding (per-layer wrapping) controls the granularity: too coarse and all-gathered parameters spike memory; too fine and collectives become latency-bound small messages.

$$
\text{state bytes/param} \approx \underbrace{2}_{bf16\ w}+\underbrace{2}_{bf16\ g}+\underbrace{4}_{fp32\ master}+\underbrace{8}_{Adam\ m,v}=16, \qquad \text{per rank} \to \frac{16P}{N}\ \text{at ZeRO-3}
$$

**Hypothetical sensitivity example.** Suppose, hypothetically, $P=7\times10^9$, $N=8$ ranks. Unsharded state is $16\cdot7$ GB $=112$ GB per rank; ZeRO-3 brings it near $14$ GB plus transient all-gather buffers and activations, comfortably fitting. Communication: all-gathers plus reduce-scatter move roughly $3\cdot2P\cdot\frac{7}{8}\approx37$ GB per rank per step. Over an effective 200 GB/s interconnect that is about $0.18$ s; if the step's compute is $1.5$ s, exposed communication after overlap might be a few percent — a clear win. Move the same job to 25 GB/s Ethernet-class links and transfer time balloons to about $1.5$ s, doubling step time: the crossover is where communication time approaches compute time, i.e. bandwidth below roughly $37\ \text{GB}/1.5\ \text{s}\approx25$ GB/s in this example. Below that, prefer ZeRO-1/2 with replicated parameters, gradient accumulation to amortise collectives over more compute, or tensor/pipeline parallelism within fast-link domains.

Probes: "FSDP versus DeepSpeed ZeRO — same thing?" — same sharding idea; FSDP is PyTorch-native with its own wrapping, prefetch and mixed-precision policies, and details like flat parameters versus per-parameter sharding (FSDP2) matter for compile and checkpointing. "Why not just use 8-bit Adam and skip sharding?" — it shrinks moments but master weights and gradients remain; combine techniques rather than choosing one. "Checkpointing a sharded model?" — gather to a full state dict on save or store shards with metadata; naive per-rank saves produce $N$ partial files nobody can load. "Activation memory still OOMs" — sharding state does nothing for activations; that is activation checkpointing, micro-batch size and sequence length territory.

Decision rules: if $16P$ bytes fits per GPU with activation headroom, then plain data parallel beats ZeRO-3's extra collectives. If it does not fit but interconnect is fast relative to step time, then ZeRO-3/FSDP is the default. If links are slow, then shard optimiser and gradients only, and accumulate gradients to raise compute per collective. If all-gather buffers spike memory, then wrap at finer granularity and limit prefetch depth. If step time grows after enabling sharding despite fitting before, then you bought memory you did not need with bandwidth you could not spare — step back a stage.

Gradient accumulation interacts favourably here: accumulating over several micro-batches before synchronising raises compute per collective, shifting the crossover bandwidth downward, at the cost of fewer optimiser steps per epoch. When interconnect is the constraint, that trade is often cheaper than dropping a ZeRO stage and running out of memory.

### Sources

- [ZeRO: Memory Optimizations Toward Training Trillion Parameter Models](https://arxiv.org/abs/1910.02054)
- [PyTorch FullyShardedDataParallel documentation](https://pytorch.org/docs/stable/fsdp.html)

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

memory vs communication trade-off

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Hurts when: small model (fits anyway), slow interconnect, tiny batch — communication-bound regime. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around memory vs communication trade-off: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: ZeRO-1 shard optimiser states, -2 + gradients, -3/FSDP + parameters; memory per GPU falls ~linearly with world size for sharded parts. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to memory vs communication trade-off; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Cost: all-gather parameters before use, reduce-scatter gradients — comm volume grows; overlap with compute hides much of it. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on memory vs communication trade-off.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “FSDP / ZeRO sharding trade-offs”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is memory vs communication trade-off. I would start by zeRO-1 shard optimiser states, -2 + gradients, -3/FSDP + parameters; memory per GPU falls ~linearly with world size for sharded parts. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

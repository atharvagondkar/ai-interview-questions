---
title: Copy 500 GB of weights to 1,000 GPUs
group: AI Engineering
order: 37
---
# Copy 500 GB of weights to 1,000 GPUs

> Category: Inference / infra maths · Difficulty: hard · Company: Anthropic · Status: single report · Sourcename: DEV / LLM Dojo — what OpenAI, Anthropic, Mistral and Meta ask

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You must copy 500 GB of weights to 1,000 GPU workers over shared 10 Gbps links. Lower bound on time, and what do you build?

## Solution

### Points

- Per-worker floor: 500 GB = 4,000 Gb; at 10 Gbps dedicated → 400 s floor per worker if link is truly per-worker.
- Shared uplink changes everything: if source/uplink is shared, total data = 500 TB; tree/broadcast distribution (peer-to-peer, torrent-style, NCCL broadcast) avoids source bottleneck.
- Build: chunked, checksummed, resumable transfer; pre-staged caches on nodes; delta updates for version changes; verify hash before load.
- Overlap: start loading/streaming layers while rest downloads; schedule rollouts to avoid thundering herd on storage.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is bandwidth arithmetic and broadcast topology.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Maths: 500 GB ≈ 4×10^12 bits. ÷10^10 bps = 400 s ≈ 6.7 min floor per worker. From one source to 1,000 workers naively = 500 TB through one link ≈ 4.6 days — hence tree broadcast depth log2(1000)≈10 hops.

## Diagram

```text
500 GB weights; per worker floor 4,000 Gb / 10 Gbps = 400 s
        |
        v
Shared source uplink? 1000 workers = 500 TB total
        |
        v
[Tree / peer broadcast: torrent-style, NCCL broadcast]
   source -> few peers -> fan out peer-to-peer
        |
        v
Chunked + checksummed + resumable; hash before load
Pre-staged node caches; delta updates; stream layers
while rest downloads; stagger to avoid thundering herd
```

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

bandwidth arithmetic and broadcast topology

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Build: chunked, checksummed, resumable transfer; pre-staged caches on nodes; delta updates for version changes; verify hash before load. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around bandwidth arithmetic and broadcast topology: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Per-worker floor: 500 GB = 4,000 Gb; at 10 Gbps dedicated → 400 s floor per worker if link is truly per-worker. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to bandwidth arithmetic and broadcast topology; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Shared uplink changes everything: if source/uplink is shared, total data = 500 TB; tree/broadcast distribution (peer-to-peer, torrent-style, NCCL broadcast) avoids source bottleneck. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on bandwidth arithmetic and broadcast topology.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Copy 500 GB of weights to 1,000 GPUs”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is bandwidth arithmetic and broadcast topology. I would start by per-worker floor: 500 GB = 4,000 Gb; at 10 Gbps dedicated → 400 s floor per worker if link is truly per-worker. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

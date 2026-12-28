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

## Deep dive — derivations, edge cases and decision rules

Three lower bounds compete, and the real answer is their maximum. First, each worker must ingest $S=500$ GB over its own 10 Gbps link: $8S/10^{10}=400$ s, regardless of topology. Second, whatever the source side can emit: if one origin with a 10 Gbps uplink feeds everyone naively, it must send $1000S$, giving $1000\cdot400=400{,}000$ s, about 4.6 days. Third, any bisection cut of the network: if the fleet sits behind aggregate cross-rack bandwidth $B_{bis}$, at least the bytes destined across that cut divided by $B_{bis}$ must elapse. Tree broadcast defeats the second bound by turning receivers into senders: in a binary tree the source sends each chunk once to a few children, who forward it, so source egress stays near $S$ while depth grows as $\log_2 1000\approx10$. But a naive store-and-forward tree multiplies latency by depth; the fix is pipelining — split weights into chunks and forward each chunk as soon as it arrives, so total time approaches

$$
T \approx \frac{8S}{B_{link}} + \text{depth}\cdot\frac{8C}{B_{link}}
$$

for chunk size $C$, where the second term is pipeline fill. With $C=64$ MB, each hop adds about $0.05$ s, so ten hops add half a second against a 400 s transfer: negligible. Shrink chunks too far, though, and per-chunk overhead (hashing, scheduling, TCP/NCCL setup) dominates; grow them and a straggler or failed node wastes more re-sent work. This is the same latency–bandwidth product reasoning as any bulk-transfer system, and saying so shows the interviewer you see the general shape.

**Hypothetical sensitivity example.** Suppose, hypothetically, links deliver only 70% of line rate after protocol overhead and contention, so effective bandwidth is 7 Gbps and the per-worker floor rises to about $400/0.7\approx571$ s. If instead each rack of 32 GPUs shares a 100 Gbps uplink, the rack must ingest $32\cdot500$ GB $=128$ Tb through that uplink, taking $128{,}000/100=1{,}280$ s even with perfect peer exchange inside the rack — the bisection bound now dominates the per-worker bound by more than a factor of two. The crossover: rack uplink stops binding when it reaches $32\cdot10=320$ Gbps, i.e. when aggregate uplink matches the sum of worker links. Below that, buying faster worker NICs changes nothing; above it, the 400 s floor rules and only compression, delta updates, or pre-staging help. Delta updates change $S$ itself: if a new checkpoint differs in 5% of bytes, effective $S$ falls to 25 GB and every bound scales down twentyfold, which is why version-to-version diffing beats topology cleverness when it applies.

Probes: "One worker dies at 90%" — chunk-level checksums and resumable manifests mean only missing chunks are re-fetched, ideally from a peer in the same rack. "Weights must be live by a deadline, not eventually" — stream layer by layer and start serving with early layers resident only if the runtime supports it; otherwise prioritise a subset of workers to full readiness rather than all workers to 90%. "Can we compress?" — bf16 weights are near-entropy; expect little from generic compression, more from quantised distribution with on-device dequantisation if quality allows. "Why not object storage for everyone?" — that just moves the source bound to the storage service's aggregate egress and your bill; it works if that egress is provisioned, which is a cost question, not a physics escape.

Decision rules: if source egress divided by fleet size is below per-worker link speed, then tree or peer broadcast is mandatory. If a rack or availability-zone cut binds, then seed at least one full copy inside each such domain first. If chunk transfer time approaches per-chunk overhead, then increase chunk size; if failure re-send cost dominates, then shrink it. If checkpoints update frequently with small diffs, then invest in delta distribution before faster links. If the deadline is below the per-worker floor of 400 s, then say so plainly: pre-stage or shrink the payload, because no topology beats ingestion bandwidth.

### Sources

- [NCCL collective communication functions, including broadcast](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2292/user-guide/docs/api/colls.html)
- [PyTorch distributed communication package](https://pytorch.org/docs/stable/distributed.html)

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

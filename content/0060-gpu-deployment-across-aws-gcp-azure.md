---
title: GPU deployment across AWS/GCP/Azure
group: AI Engineering
order: 60
---
# GPU deployment across AWS/GCP/Azure

> Category: Cloud deployment · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Deploy an LLM service on AWS, GCP and Azure for enterprise customers. Reference architecture and portability plan.

## Solution

### Points

- Core: containers (EKS/GKE/AKS), standard ingress, object storage abstraction, IaC modules per cloud.
- GPU reality: instance availability/quotas differ per cloud/region; capacity reservation and fallback regions planned.
- Native edges behind interfaces: managed vector DB, secrets, observability; avoid deep lock-in in core path.
- Ops parity: same eval/smoke suite per cloud, cost dashboards per deployment, upgrade cadence defined.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is portable core, native edges, per-cloud reality.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
[Core: containers, standard ingress, IaC modules]
     |              |              |
     v              v              v
  AWS (EKS)      GCP (GKE)     Azure (AKS)
     |              |              |
     +--------------+--------------+
                    v
Object storage abstraction; native edges behind
interfaces: vector DB, secrets, observability
GPU quotas/availability differ: reserve capacity,
plan fallback regions
Same eval/smoke suite + cost dashboard per cloud
```

## Deep dive — derivations, edge cases and decision rules

Portability is an economic decision disguised as an architecture one. The portable core — containerised inference server (vLLM/TGI-class), OpenAI-compatible API surface, object storage for weights, a vector store behind an interface, OpenTelemetry traces — can run on EKS, GKE, and AKS with per-cloud IaC modules. What cannot be abstracted away is GPU reality: instance families, quotas, and regional availability differ (H100/H200-class capacity is rationed everywhere), interconnect and driver/CUDA versions differ, and managed services (identity, secrets, load balancing, spot/preemptible semantics) have non-identical behaviours. Capacity maths drives the design. If one GPU serves $q$ requests/s at your latency SLO and peak demand is $Q$, you need $\lceil Q/q \rceil$ GPUs plus headroom for zone failure and rolling upgrades — typically $+30$–$50\%$ — and that fleet must be *obtainable*: on-demand GPU capacity is not guaranteed, so production deployments reserve capacity (AWS Capacity Blocks/Reservations, GCP reservations/committed use, Azure reserved capacity) for the baseline and burst on on-demand/spot where interruption is tolerable. Cost comparison must be per served token at SLO, not per GPU-hour: $$\text{cost/token} = \text{GPU-hour price} / (\text{tokens/s at SLO} \times 3600 \times \text{utilisation})$$

where utilisation is where multi-cloud usually loses — three half-empty fleets cost more than one well-packed fleet, because each cloud/region needs its own headroom and minimum replica count for availability. Egress and data-residency constraints can dominate: serving EU enterprise customers from EU regions in their chosen cloud is often the actual requirement, making "multi-cloud" really "deploy into the customer's cloud", a different architecture (single-tenant cells, customer-managed keys, no cross-cloud data flow).

**Hypothetical worked example.** Baseline demand needs 8 GPUs at peak, 3 at trough (diurnal ratio ~2.7×). Single cloud: reserve 4 (covering median load), burst 4 on-demand at peak; at hypothetical reserved USD 2.20/GPU-hour and on-demand USD 3.50, daily cost $\approx 4 \times 24 \times 2.20 + 4 \times 8 \times 3.50 = 211 + 112 = $ USD 323/day. Naive three-cloud active-active splitting the same demand: each cloud needs minimum 2 replicas for zone redundancy plus headroom, so reserved baseline becomes $3 \times 3 = 9$ GPUs before bursting — cost roughly doubles for the same traffic, buying resilience against a full-cloud outage whose probability may not justify it. Sensitivity: if one enterprise customer contractually requires Azure EU and pays a premium covering a dedicated 2-GPU cell, that cell is profitable in isolation; the crossover rule is per-cell P&L, not global elegance. Spot/preemptible for batch/offline inference at 60–70% discount wins when jobs checkpoint and tolerate interruption; for online serving, spot only for overflow capacity above the reserved baseline, with graceful drain on preemption notice (often 30 s–2 min depending on cloud). Quantisation or a smaller model that fits a cheaper GPU tier (e.g. L4/A10-class instead of H100) can cut cost/token more than any cloud arbitrage — evaluate hardware-model fit per cloud, since the cheapest GPU differs by provider.

**Edge cases and probes.** Quota is the silent launch blocker: new accounts often have zero GPU quota in target regions; request increases weeks ahead and verify by actually launching. Driver/CUDA/container compatibility must be pinned and smoke-tested per cloud — the same image can fail on one cloud's node image. Weight distribution: pulling 100+ GB of weights per node scale-up is slow; use regional object storage, node-local caching, or snapshot-based images, and measure cold-start to first token. Observability parity: identical dashboards and alerts per deployment, with cost dashboards per cloud/tenant, or the third cloud becomes the unmonitored one. Upgrade cadence: canary per cloud with the same eval/smoke suite; never upgrade all clouds simultaneously. Lock-in audit: list every native service in the core path (identity, queue, vector DB) and price the exit; keep native edges at the periphery. Compliance: data residency, customer-managed encryption keys, and audit log export differ per cloud and per customer contract — these are requirements inputs, not afterthoughts.

**Decision rules.** Default to one primary cloud with reserved baseline + burst; add a cloud only when a customer contract, residency rule, or capacity shortage pays for its cell, evaluated per-cell. Reserve capacity for baseline load you are confident about for 3+ months; keep burst on on-demand/spot with interruption-tolerant design. Compare clouds on cost per million tokens at SLO including utilisation and egress, refreshed quarterly, not on headline GPU-hour prices. Require the same eval/smoke suite green in every cloud before traffic shifts; treat quota verification (real launch test) as a launch gate. Keep the inference core portable (containers, standard APIs) and confine native services behind interfaces with a written exit cost.

### Sources

- AWS Labs, Capacity Blocks for ML Practical Guide: https://awslabs.github.io/accelerated-compute-tutorials/ai-infra/capacity-blocks-guide/
- Kubernetes documentation, Schedule GPUs: https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

portable core, native edges, per-cloud reality

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around portable core, native edges, per-cloud reality: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Core: containers (EKS/GKE/AKS), standard ingress, object storage abstraction, IaC modules per cloud. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to portable core, native edges, per-cloud reality; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: GPU reality: instance availability/quotas differ per cloud/region; capacity reservation and fallback regions planned. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Native edges behind interfaces: managed vector DB, secrets, observability; avoid deep lock-in in core path. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on portable core, native edges, per-cloud reality.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “GPU deployment across AWS/GCP/Azure”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is portable core, native edges, per-cloud reality. I would start by core: containers (EKS/GKE/AKS), standard ingress, object storage abstraction, IaC modules per cloud. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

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

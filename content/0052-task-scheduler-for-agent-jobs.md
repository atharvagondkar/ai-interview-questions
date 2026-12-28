---
title: Task scheduler for agent jobs
group: AI Engineering
order: 52
---
# Task scheduler for agent jobs

> Category: System design · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design a scheduler for long-running agent tasks: priorities, retries, cancellation, exactly-once effects.

## Solution

### Points

- Queue with priority + fairness per tenant; workers lease tasks with heartbeat; visibility timeout for crash recovery.
- Idempotency: step-level checkpoints, idempotency keys on tool writes so retries don't double-send/double-charge.
- Cancellation: cooperative (check flag between steps) + hard kill; partial results preserved and labelled.
- Observability: per-task trace, cost accounting, dead-letter queue with replay tooling.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is durable execution for non-deterministic jobs.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Agent task -> [Queue: priority + per-tenant fairness]
        |
        v
[Worker leases task + heartbeat; visibility timeout]
        |
        v
Step checkpoints + idempotency keys on tool writes
  (retries never double-send / double-charge)
        |
   +----+-------------+
   v                  v
Complete        Cancel: cooperative flag between
                steps + hard kill; partials labelled
Dead-letter queue + replay; per-task trace + cost
```

## Deep dive — derivations, edge cases and decision rules

The core impossibility to name: exactly-once *execution* of a non-deterministic agent step is unattainable — a worker can crash after the tool's side effect but before recording it, and no protocol distinguishes "crashed before" from "crashed after". What is attainable is exactly-once *effect*, by making every side effect idempotent and every retry safe. The mechanism is a lease plus checkpoint discipline. A worker leases a task for a visibility timeout $V$ and heartbeats every $h \ll V$; if heartbeats stop, the lease expires and another worker resumes from the last checkpoint. Choose $V$ from the step-time distribution: if a step's p99 duration is $S_{99}$, you need $V > S_{99} + \text{clock skew margin}$ or slow-but-alive workers get duplicated, yet every second added to $V$ is a second of stall after a real crash. Heartbeats decouple the two: with $h = 5$ s and $V = 30$ s, crash detection takes at most 30 s while steps may run for minutes, provided heartbeat is on a separate thread from step execution. Fencing tokens close the remaining hole: each lease carries a monotonically increasing epoch, and writes to the checkpoint store (and ideally to downstream systems) are rejected if the epoch is stale, so a zombie worker that wakes after losing its lease cannot overwrite the new owner's progress. Checkpoint granularity trades cost against rework: checkpointing after every step costs a write per step but bounds lost work to one step; if a step costs $C$ in model spend and checkpointing costs $w$, checkpoint when

$$P(\text{crash during step}) \times C > w$$

which for expensive model steps is essentially always. Crucially, checkpoint the *tool result*, not just the plan: on resume, replaying a recorded result is free and deterministic, whereas re-calling the model re-rolls non-deterministic dice and may choose a different action than the one whose side effect already happened.

**Hypothetical worked example.** Suppose 5,000 agent tasks/day averaging 12 steps, each step 20 s of wall time and a hypothetical USD 0.05 model cost, so USD 0.60 and 4 minutes per task. Worker crash rate: 0.5% of tasks experience a crash mid-run, i.e. 25 tasks/day. With per-step checkpoints, each crash loses at most one step: expected rework $25 \times 0.5$ steps average $\approx 12.5$ steps, about USD 0.63/day — negligible. Without checkpoints (restart from scratch), each crash loses on average 6 steps: $25 \times 6 \times 0.05 = $ USD 7.50/day and, worse, re-executes write tools unless they are idempotent. The sensitivity that matters is step cost: if steps use a frontier model at USD 0.50/step, no-checkpoint rework becomes USD 75/day and checkpoint writes at even USD 0.001 each ($5{,}000 \times 12 \times 0.001 = $ USD 60/day in write costs at that inflated price — realistically far cheaper) still win once crash rate exceeds ~0.4%. Priority scheduling has a similar crossover: strict priority starves low-priority tenants under sustained load, so use weighted fair queuing with aging — effective priority rises with wait time — guaranteeing low tiers a minimum share, say 10% of worker capacity, while high tiers get latency.

**Edge cases and probes.** "Why not just use a cron/queue library?" — the hard parts are agent-specific: non-deterministic replay, tool side effects, cost budgets, and cooperative cancellation between steps (you cannot safely kill mid-tool-call if the tool is charging a card; you set a flag checked at step boundaries, plus a hard kill only after a grace period). Cancellation must also release reservations and label partial results as partial, never silently presenting them as complete. Poison tasks that crash every worker must go to a dead-letter queue after bounded attempts (e.g. 3) with the trace attached, or they will consume the fleet. Retry policy: exponential backoff with jitter for transient tool errors, no retry for deterministic failures (validation, permission), and a per-task cost ceiling that parks the task for human approval instead of looping spend.

**Decision rules.** Require idempotency keys on all write tools and fencing epochs on checkpoint writes before launch; these two convert duplicates from corruption into waste. Set heartbeat $h \leq V/5$ and $V$ at least 3× the p99 heartbeat gap, and run heartbeats off the execution thread. Checkpoint after every step whose model cost exceeds ~100× the checkpoint write cost — in practice, every step. Cap attempts at 3 with backoff, then dead-letter with replay tooling; alert if dead-letter rate exceeds ~0.5% of tasks. Guarantee each tenant/priority class a minimum capacity share via weighted fair queuing with aging; if p95 queue wait for the lowest class exceeds its SLO for a week, add capacity or renegotiate the SLO rather than letting starvation be silent.

### Sources

- Temporal documentation (durable execution, retries, cancellation): https://docs.temporal.io/
- Kubernetes documentation, Jobs: https://kubernetes.io/docs/concepts/workloads/controllers/job/

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

durable execution for non-deterministic jobs

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around durable execution for non-deterministic jobs: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Queue with priority + fairness per tenant; workers lease tasks with heartbeat; visibility timeout for crash recovery. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to durable execution for non-deterministic jobs; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Idempotency: step-level checkpoints, idempotency keys on tool writes so retries don't double-send/double-charge. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on durable execution for non-deterministic jobs.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Task scheduler for agent jobs”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is durable execution for non-deterministic jobs. I would start by queue with priority + fairness per tenant; workers lease tasks with heartbeat; visibility timeout for crash recovery. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

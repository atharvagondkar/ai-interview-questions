---
title: A2A multi-agent orchestration
group: AI Engineering
order: 56
---
# A2A multi-agent orchestration

> Category: Agents / A2A · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design multi-agent orchestration (A2A-style) for a research task: planner, workers, critic. When is multi-agent worth it?

## Solution

### Points

- Worth it when subtasks parallelise and contexts must stay separate; single agent with good tools wins otherwise — say so.
- Contracts: task spec, result schema, budget per agent, shared state store, critic/verifier with rejection power.
- Failure: partial results, agent disagreement resolution, loop/step budgets, cost ceiling per task.
- Eval: end-task success and cost vs single-agent baseline on same suite — multi-agent must earn its complexity.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is coordination cost vs parallelism gains.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Research task -> [Planner: task spec, budgets]
        |
   +----+----+----+
   v    v    v    v
 Worker Worker Worker   (parallel, separate contexts)
   |    |    |
   +----+----+
        v
[Shared state store: result schemas]
        |
        v
[Critic/verifier: rejection power] -> final answer
Failure: partials, disagreement, loop/cost ceilings
Must beat single-agent baseline on success + cost
```

## Deep dive — derivations, edge cases and decision rules

A2A standardises the agent-to-agent boundary where MCP standardises agent-to-tool: each agent publishes an Agent Card (identity, endpoint, skills, auth schemes, streaming/push capabilities) discoverable at a well-known URL, and work is modelled as a stateful Task with a lifecycle (submitted, working, input-required, completed, failed, canceled), exchanging Messages and producing Artifacts, over JSON-RPC/HTTP with SSE streaming or push notifications for long tasks. The remote agent is deliberately opaque — you see its contract, not its prompts or tools — which is what makes cross-team and cross-vendor delegation possible, and also what makes debugging and trust harder. The decision of whether multi-agent is worth it reduces to an inequality. Let a single agent take time $T_1$ and cost $C_1$. Splitting into $k$ parallel workers each taking $T_w$ plus planner and critic overhead $T_o$ gives wall time $\approx T_o + \max_i T_{w,i}$ only if subtasks are truly independent; cost becomes $C_o + \sum_i C_{w,i}$, almost always higher than $C_1$ because each worker re-reads context and the critic re-reads outputs. Multi-agent wins when (a) parallelism cuts wall time enough to matter, (b) context isolation improves quality (each worker's context stays clean and specialised), or (c) different trust/tool boundaries require separation. It loses when subtasks share evolving state, because then coordination messages, merge conflicts, and duplicated context eat the gains — Amdahl's law with a serial fraction that grows with coupling. Error compounding cuts both ways: if each of $k$ workers succeeds with probability $p$ and all outputs are needed, joint success is

$$p^k$$

(worse than single agent at same $p$), but a critic with rejection power converts this into retry-until-accepted, trading cost for reliability — worthwhile only if the critic's judgement is better than chance at catching the workers' actual failure modes, which must be measured, not assumed.

**Hypothetical worked example.** Research task: single agent, 20 sequential search-read-summarise steps at 15 s each $= 300$ s, cost a hypothetical USD 0.80. Multi-agent: planner 20 s, 5 workers in parallel each covering one subtopic in 60 s, critic 30 s, synthesis 40 s: wall time $= 20 + 60 + 30 + 40 = 150$ s, half the latency. Cost: planner USD 0.10 + workers $5 \times 0.25 = 1.25$ + critic 0.20 + synthesis 0.15 $=$ USD 1.70, over double. If the product values latency (interactive research) that trade may win; for overnight batch reports it clearly loses. Reliability sensitivity: worker success $p = 0.9$ each, all five needed: $0.9^5 \approx 0.59$ without critic. Critic catches 80% of bad outputs and triggers one retry: per-worker effective success $\approx 0.9 + 0.1 \times 0.8 \times 0.9 \approx 0.972$, joint $\approx 0.87$ — but expected cost rises by retry spend, and if critic catch rate is really 30%, joint success is only ~0.72 while cost still climbs. The crossover: fund the critic only after measuring its catch rate on seeded bad outputs; below ~50% catch rate, spend the same money on a stronger single agent or best-of-$n$ sampling with a verifier.

**Edge cases and probes.** Disagreement between workers: resolve by evidence (citations, source quality) and critic adjudication, not majority vote among correlated models sharing biases. Partial failure: one worker times out — return synthesis over completed artifacts labelled partial, with per-agent budgets and deadlines enforced by the orchestrator, since a hung remote agent otherwise hangs the task; A2A task states and cancellation exist precisely for this. Loop risk: agents delegating in a cycle or critic rejecting forever — cap rounds (e.g. 2 critic iterations), total steps, and total cost per task, with graceful degradation to best-so-far artifact. Trust: an Agent Card is a claim, not a proof — authenticate callers, verify card provenance for cross-org use, and treat artifacts from remote agents as untrusted input (injection can ride in a worker's report into the synthesiser). "Why not one agent with sub-agents as tools?" — often the right answer internally; A2A earns its keep across organisational/framework boundaries where opacity and standard discovery matter.

**Decision rules.** Require multi-agent to beat the single-agent baseline on the same eval suite on end-task success per dollar, not just success — if it cannot, ship single agent. Adopt parallel workers only when subtasks are independent enough that serial fraction stays under ~30% and wall-time saving exceeds ~2×. Cap per-task cost at a pre-set multiple (e.g. 3× single-agent median) with hard abort and partial-result return. Measure critic catch rate on seeded failures before giving it rejection power; below 50%, demote it to advisory. Enforce per-agent deadlines, max critic rounds of 2, and schema-validated artifacts at every boundary.

### Sources

- A2A Protocol, Key Concepts (Agent Card, Task, Artifact): https://a2a-protocol.org/latest/topics/key-concepts/
- A2A Protocol, Agent Discovery: https://a2a-protocol.org/latest/topics/agent-discovery/

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

coordination cost vs parallelism gains

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Contracts: task spec, result schema, budget per agent, shared state store, critic/verifier with rejection power. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Failure: partial results, agent disagreement resolution, loop/step budgets, cost ceiling per task. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around coordination cost vs parallelism gains: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Worth it when subtasks parallelise and contexts must stay separate; single agent with good tools wins otherwise — say so. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on coordination cost vs parallelism gains.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “A2A multi-agent orchestration”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is coordination cost vs parallelism gains. I would start by worth it when subtasks parallelise and contexts must stay separate; single agent with good tools wins otherwise — say so. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

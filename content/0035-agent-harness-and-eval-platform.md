---
title: Agent harness and eval platform
group: AI Engineering
order: 35
---
# Agent harness and eval platform

> Category: Agents / harness · Difficulty: very hard · Company: OpenAI · Status: single report · Sourcename: DEV / LLM Dojo — what OpenAI, Anthropic, Mistral and Meta ask

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design a harness for running a tool-using agent safely, and an evaluation platform on top of it.

## Solution

### Points

- Harness: sandboxed tool execution, scoped credentials, timeouts/budgets per run, deterministic replay from trace, human approval hooks.
- Trace schema: prompts, tool calls/args/results, tokens, latency, cost — every run inspectable and replayable.
- Eval platform: task suites with graders (deterministic + model + human), slice reporting, regression gates in CI, flake handling via repeats.
- Safety: prompt-injection via tool outputs treated as data, egress controls, secret redaction in traces.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is sandboxing, traces and reproducible evals.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Task -> [Harness: sandbox, scoped credentials,
         timeouts/budgets, approval hooks]
              |
              v
        Tool calls (outputs = data, not instructions)
              |
              v
[Trace: prompts, calls/args/results, tokens, cost]
              |
              v
[Eval platform: suites, graders, slice reports,
 regression gates in CI, replay from trace]
Egress controls + secret redaction in traces
```

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

sandboxing, traces and reproducible evals

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Trace schema: prompts, tool calls/args/results, tokens, latency, cost — every run inspectable and replayable. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Eval platform: task suites with graders (deterministic + model + human), slice reporting, regression gates in CI, flake handling via repeats. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around sandboxing, traces and reproducible evals: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Harness: sandboxed tool execution, scoped credentials, timeouts/budgets per run, deterministic replay from trace, human approval hooks. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on sandboxing, traces and reproducible evals.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Agent harness and eval platform”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is sandboxing, traces and reproducible evals. I would start by harness: sandboxed tool execution, scoped credentials, timeouts/budgets per run, deterministic replay from trace, human approval hooks. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

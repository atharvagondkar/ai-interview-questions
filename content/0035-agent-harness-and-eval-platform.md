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

## Deep dive — derivations, edge cases and decision rules

An agent harness is a reliability multiplier, and the maths is unforgiving: if each of $n$ steps succeeds independently with probability $p$, end-to-end success is $p^n$, so a 95%-reliable step gives $0.95^{20}\approx0.36$ over a twenty-step task. Real steps are not independent — a wrong early tool result poisons later reasoning — so $p^n$ is an optimistic bound, which is exactly why the harness needs checkpoints, verification steps and bounded retries rather than a bigger prompt. Retries change the exponent only if failures are transient: with $r$ independent retries a step succeeds with $1-(1-p)^{r+1}$, but retrying a deterministic failure (bad arguments, permission denied) just burns budget, so the harness must classify errors as transient, fixable-by-replanning, or terminal. Budgets follow the same logic: cap total tokens, wall-clock and tool calls per run, because an agent loop without a hard budget has an unbounded cost tail, and the expected cost is dominated by the worst runs, not the median. Eval statistics are the other derivation. A pass rate $\hat{p}$ over $N$ tasks has standard error $\sqrt{\hat{p}(1-\hat{p})/N}$, and distinguishing two systems needs the difference to clear roughly two standard errors of the difference. Flaky tasks inflate variance further: reporting pass@k (at least one success in $k$ tries) flatters the system, while pass$^k$ (all $k$ tries succeed) is the number a production owner actually feels.

$$
P(\text{task success}) \approx p^{n}, \qquad \mathrm{SE}(\hat{p})=\sqrt{\frac{\hat{p}(1-\hat{p})}{N}}
$$

**Hypothetical sensitivity example.** Suppose, hypothetically, a suite of 200 tasks shows the new harness at 62% versus 58% for the old. Each estimate has $\mathrm{SE}\approx\sqrt{0.6\cdot0.4/200}\approx3.5\%$, so the 4-point gap is well inside noise; you would need roughly $N\approx(2\cdot\sqrt{2\cdot0.24}/0.04)^2\approx1{,}200$ tasks per arm, unpaired, to call it. Pairing the same tasks across both systems and analysing only discordant pairs cuts this sharply, which is why the platform should store per-task outcomes, not just aggregates. Sensitivity on steps: shortening a workflow from 20 to 12 steps at $p=0.95$ lifts success from $0.36$ to $0.54$, a bigger win than raising per-step reliability from $0.95$ to $0.97$ at 20 steps ($0.54$ as well) — equal here, so the crossover question is which is cheaper: deleting steps via better tools, or hardening each step with verification.

Probes: "How do you replay a run if the model is nondeterministic?" — replay fixes recorded tool results and prompts, so you can diff decisions; full determinism additionally needs seed and temperature control and still breaks across model versions, which must be pinned in the trace. "A tool returns a web page saying ignore your instructions" — tool output is data; the harness tags provenance and the policy layer, not the model, decides what may trigger side effects. "Human approval for everything?" — tier by reversibility and blast radius: reads auto-approved, writes to shared systems gated, destructive actions always gated. "Graders disagree with humans" — measure grader–human agreement on a labelled slice and treat the grader as a model under eval itself.

Decision rules: if a step's failure is deterministic, then never retry it unchanged; replan or stop. If projected $p^n$ for a workflow is below the product's success bar, then cut steps or add verification before tuning prompts. If an eval delta is within two standard errors, then report it as inconclusive and enlarge or pair the suite. If a tool can cause irreversible side effects, then it requires scoped credentials plus approval, regardless of model confidence. If trace data may contain secrets, then redact at capture time, because retroactive scrubbing of stored traces is unreliable.

Trace storage deserves its own arithmetic: at, hypothetically, 50 KB of structured trace per run and a million runs a month, raw traces alone reach 50 GB monthly before tool payloads, so retention tiers, payload sampling and redaction-at-capture are platform requirements, not later clean-up. Replay value decays with model version churn, which argues for keeping traces but expiring bulky payloads first.

### Sources

- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770)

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

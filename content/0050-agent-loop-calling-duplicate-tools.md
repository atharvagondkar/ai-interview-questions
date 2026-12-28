---
title: Agent loop calling duplicate tools
group: AI Engineering
order: 50
---
# Agent loop calling duplicate tools

> Category: Agents / debugging · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your agent repeatedly calls the same tool with the same arguments and loops. Diagnose and fix.

## Solution

### Points

- Instrument traces: step count, repeated (tool,args) signatures, progress signals; reproduce with failing task set.
- Causes: tool result not in context/truncated, ambiguous result format, no memory of attempted actions, weak stopping criterion.
- Fixes: idempotency keys, duplicate-call guard in harness, structured tool results, step/cost budget with graceful exit.
- Eval: loop rate and steps-per-success on task suite as regression metrics.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is loop detection, state, stopping criteria.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Agent step -> tool call (tool, args) -> result
   ^                                      |
   |________ same call again? ____________|
        |
        v
Trace check: repeated signatures, progress signals,
  result truncated / missing from context?
        |
        v
Fix: duplicate-call guard, idempotency keys,
  structured results, memory of attempted actions,
  step/cost budget with graceful exit
Regression: loop rate, steps-per-success
```

## Deep dive — derivations, edge cases and decision rules

A duplicate-call loop is a state-visibility failure before it is a model failure. The agent chooses its next action from context; if the previous tool result was truncated, summarised away, returned in a format the model cannot parse, or never appended, then from the model's viewpoint the call genuinely has not happened, and re-issuing it is locally rational. Formalise progress with a signature $s_t = (\text{tool}, \text{canonical args})$ and a state hash $h_t$ of the environment (or of accumulated results). A loop is $s_t = s_{t-k}$ with $h_t = h_{t-k}$: same call, no state change. The same call with a changed $h$ — polling a job status, paging through results with a cursor the model forgot to increment is the opposite — may be legitimate. This distinction is why a naive "block any repeat" guard breaks polling and pagination, while a guard keyed on (signature, unchanged state, no new information in result) catches true loops. Cost compounds because context grows: if each step appends $c$ tokens of tool result and the prompt is re-sent, total input tokens over $n$ steps scale as

$$\sum_{t=1}^{n} (P + tc) = nP + c\,n(n+1)/2$$

i.e. quadratic in steps. A 30-step loop with $c = 2{,}000$ result tokens burns roughly $2000 \times 465 = 930{,}000$ input tokens on repeated context alone, before output tokens — loops are a cost incident, not just a latency one. Idempotency keys convert the worst case from harm to waste: if a write tool keys on $\text{hash}(\text{task id}, \text{tool}, \text{canonical args})$, the duplicate returns the recorded result instead of re-executing, so double-charge and double-send become impossible even while the loop persists.

**Hypothetical worked example.** Suppose 10,000 agent tasks/day, baseline loop rate 3%, each loop running to a 25-step cap instead of a normal 6 steps. Extra steps $= 10{,}000 \times 0.03 \times 19 = 5{,}700$ steps/day. At a hypothetical USD 0.04 per step all-in, that is USD 228/day of pure loop spend, plus tail latency for 300 users. Now compare fixes: a duplicate-signature guard that injects "you already called X with these args; result was Y — choose a different action or finish" typically breaks most loops within 1–2 extra steps, cutting extra steps to about $300 \times 2 = 600$, a ~90% reduction for near-zero engineering cost. The crossover question is when to stop nudging and hard-stop: if the guard fires 3 times on the same signature, empirical recovery probability is low, so abort with a partial-result summary rather than spending the remaining budget. Sensitivity: if per-step cost rises 10× with a frontier model, the same loop rate costs USD 2,280/day, which justifies a much tighter step cap (e.g. 12) and cheaper-model routing for routine steps; if tasks are high-value (USD 50 margin each), a generous cap with human escalation beats aborting.

**Edge cases and probes.** "Just lower temperature" — loops often occur at temperature 0 precisely because the same context deterministically yields the same call; a small temperature or an explicit guard message breaks the fixed point, but neither fixes missing state. Check first whether the tool result actually reached the context: silent truncation of long results, results appended to a scratchpad the model is not shown, and parallel tool calls where one result overwrites another are common root causes. Ambiguous results ("OK", empty list, null) invite retry; return structured results with status, counts, and a next-action hint. Legitimate repetition — retry after a transient 503, polling until status flips — must be whitelisted by tool type with its own cap and backoff, distinguished by changing state or elapsed time. Multi-agent setups can loop across agents (A delegates to B, B delegates back), so signature tracking needs a task-level trace id, not per-agent memory. Also guard near-duplicates: same tool, args differing only in whitespace or an irrelevant field — canonicalise args before hashing.

**Decision rules.** Instrument first: alert if loop rate exceeds ~1% of tasks or p95 steps-per-success rises 20% week over week. Ship the harness guard when a signature repeats twice with unchanged state; hard-stop at three guard firings or when step cost exceeds a per-task budget set as a fraction (say 10%) of task value. Require idempotency keys on every write tool before launch — non-negotiable, because the guard reduces frequency, keys eliminate harm. Fix result formatting (structured, truncated-with-summary, explicit "no results" vs error) before blaming the model or swapping it. Add loop rate and steps-per-success to the regression suite; a prompt change that cuts loop rate but doubles steps elsewhere is not a win.

### Sources

- Yao et al., ReAct: Synergizing Reasoning and Acting in Language Models: https://arxiv.org/abs/2210.03629
- Schick et al., Toolformer: Language Models Can Teach Themselves to Use Tools: https://arxiv.org/abs/2302.04761

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

loop detection, state, stopping criteria

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Fixes: idempotency keys, duplicate-call guard in harness, structured tool results, step/cost budget with graceful exit. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around loop detection, state, stopping criteria: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Instrument traces: step count, repeated (tool,args) signatures, progress signals; reproduce with failing task set. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to loop detection, state, stopping criteria; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on loop detection, state, stopping criteria.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Agent loop calling duplicate tools”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is loop detection, state, stopping criteria. I would start by instrument traces: step count, repeated (tool,args) signatures, progress signals; reproduce with failing task set. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

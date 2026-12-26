---
title: Evaluating agent trajectories
group: AI Product Manager
order: 30
---
# Evaluating agent trajectories

> Category: Evals / agents · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your agent takes 12 steps to finish a task. How do you evaluate the trajectory, not just the final answer?

## Solution

### Points

- Trace evals: correct tool choice, argument accuracy, redundant loops, policy compliance per step; final outcome alone hides lucky successes.
- Failure taxonomy: planning, tool, retrieval, execution, stopping errors — counts drive roadmap, not anecdotes.
- Methods: deterministic step checks, model-graded trajectory rubric calibrated to humans, replay with mutated steps.
- Online: steps per success, cost per success, human intervention rate; alert on trajectory drift after model/prompt changes.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Evaluating agent trajectories”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — step-level credit assignment — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Task -> step 1 -> step 2 -> ... -> step 12 -> outcome
          |          |                   |
          v          v                   v
   Tool choice?  Args right?    Loops / policy breach?
          \          |                   /
           v         v                  v
   Failure taxonomy: planning | tool | retrieval
                     execution | stopping
                        |
                        v
   Deterministic checks + calibrated trajectory rubric
   Online: steps/success, cost/success, interventions
```

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

step-level credit assignment

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Methods: deterministic step checks, model-graded trajectory rubric calibrated to humans, replay with mutated steps. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around step-level credit assignment: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Trace evals: correct tool choice, argument accuracy, redundant loops, policy compliance per step; final outcome alone hides lucky successes. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to step-level credit assignment; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Failure taxonomy: planning, tool, retrieval, execution, stopping errors — counts drive roadmap, not anecdotes. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove step-level credit assignment, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Evaluating agent trajectories”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is step-level credit assignment. I would start by trace evals: correct tool choice, argument accuracy, redundant loops, policy compliance per step; final outcome alone hides lucky successes. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

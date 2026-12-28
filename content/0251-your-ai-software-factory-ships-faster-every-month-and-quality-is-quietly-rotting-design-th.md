---
title: 'Your AI software factory ships faster every month and quality is quietly rotting — design the anti-slop system'
group: AI Engineering
order: 251
---
# Your AI software factory ships faster every month and quality is quietly rotting — design the anti-slop system

> Category: Coding agents / software factory · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Leadership wants a lights-out software factory: agents pick up tickets and incidents and open PRs autonomously. PR volume is up 4x, review queue is saturated, escaped defects and rework are rising. Design the factory so speed does not manufacture slop: what gates, metrics and human roles?

## Angle

Slop is an economics problem: generation cost collapsed, review cost did not. Match forward pressure with back pressure, plan by expected pain, and measure quality over codebase evolution, not PR count.. Strong answers specify state, idempotency, negative tests and observability, and prove the mechanism against denied, duplicated and adversarial cases — not only the happy path. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Define slop operationally: output whose producer effort is far below the consumer's understanding effort — 1,000-line PRs and 10-page docs nobody can review. Autonomy without accountability just moves cost to reviewers and on-call.
- Forward pressure starts work automatically (tickets/incidents -> candidate PRs). It is only safe with equal back pressure: agentic code review and testing, strong CI, linters/type/architecture checks, formal verification where feasible — gates agents can hill-climb against without waiting days for humans.
- Evidence bar: SlopCodeBench-style evaluation (evolving a codebase across checkpoints, not greenfield demos) shows unattended models degrade quality over time, with bad patterns amplifying across generations. Greenfield benchmark scores do not license lights-out operation on a brownfield codebase.
- Plan by expected pain = probability of later change x cost of change: two-sentence YOLO prompt for throwaway code, deep spec/plan review for core paths. Spec depth is an investment decision, not a ritual.
- Keep humans reviewing a risk-based subset: architecture, security, money paths, irreversible migrations. Align visually (mockups, tables, diagrams) instead of walls of agent text to cut review cost per decision.
- Metrics that expose rot: review minutes per accepted change, rework rate, escaped defects, incidents per agent-authored change, % merged unreviewed, codebase-health trends. PR volume and tokens generated are vanity metrics.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Coding agents / software factory
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: factory tiers changes by blast radius — docs/tests/config auto-merge behind CI+agentic review; feature code needs back-pressure gates green plus sampled human review; core/payment paths need plan approval before code and human PR review. Forward pressure throttled when review queue or escaped-defect budget is breached: the factory slows itself instead of manufacturing unreviewable inventory.

The quantitative spine to state out loud is:

$$\text{expected pain}=P(\text{later change})\times\text{cost of change}\qquad\text{slop}=\frac{\text{consumer understanding effort}}{\text{producer effort}}\gg1$$

Generation cost collapsed while review cost did not: plan depth by expected pain and match forward pressure with back pressure, or the factory manufactures unreviewable inventory. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- **Fully lights-out factory** — when: Only for low-blast-radius change classes with proven gate evidence.
- **Human reviews everything** — when: Small team, low volume, high risk — until review becomes the bottleneck that creates shadow shortcuts.

## Traps

- Measuring factory success by PRs/tokens/agent runtime instead of accepted, surviving changes.
- Removing human review before back-pressure gates exist — autonomy first, accountability later.
- Judging agents on greenfield demos while production work is codebase evolution.
- One spec depth for everything: YOLO on core paths, 20-page specs for throwaway scripts.

## Follow-ups

**1. When can humans stop reading code?**
When back-pressure evidence (gates, canaries, escaped-defect rates) proves it per change class — earned per tier, never declared globally.

**2. How do you stop agents gaming the gates?**
Held-out tests, mutation/architecture checks, sampled human audit, and gates the agent cannot edit.

**3. What is the first gate you would build?**
The cheapest deterministic sensor for the most common failure class, with LLM-consumable failure messages so agents self-correct in-loop.

## Closing

I would build the factory as good engineering with an agent in the build step: forward pressure matched by back pressure, planning depth priced by expected pain, humans on the risk subset, and quality measured over time — speed that survives review, not slop at scale.

## Source & status

- Status: practice-style — practice-style, derived from the source post/talk; not claimed as asked at any company.
- Source: Dex Horthy, 12 Rules for a Software Factory That Doesn't Ship Slop (AI Engineer Code 2026), via Himanshu Gupta's 8-day list (practice-style, derived; not claimed as asked) — https://www.youtube.com/watch?v=-NFMsM2y0Vk

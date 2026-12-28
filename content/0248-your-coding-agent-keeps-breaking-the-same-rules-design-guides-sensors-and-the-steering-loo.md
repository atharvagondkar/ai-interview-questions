---
title: 'Your coding agent keeps breaking the same rules: design guides, sensors and the steering loop'
group: AI Engineering
order: 248
---
# Your coding agent keeps breaking the same rules: design guides, sensors and the steering loop

> Category: Agents / harness · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A coding agent repeatedly violates architecture boundaries, skips tests and invents APIs. Adding more instructions to AGENTS.md has stopped helping. Design the outer harness: feedforward guides vs feedback sensors, computational vs inferential controls, and the human steering loop that improves the harness instead of fixing code by hand.

## Angle

Guides steer before action, sensors catch after; computational controls are cheap/deterministic, inferential are semantic/costly — and recurring failures improve the harness, not just the diff.. Strong answers specify state, idempotency, negative tests and observability, and prove the mechanism against denied, duplicated and adversarial cases — not only the happy path. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Split controls by timing: guides (feedforward) raise first-attempt success — conventions, architecture maps, skills, scaffolds/templates, API references; sensors (feedback) observe after action and enable self-correction — tests, linters, type checks, structural/architecture tests, AI review.
- Split again by execution: computational guides/sensors are deterministic, fast and cheap (run every change: lint, types, unit/contract tests, dependency-boundary checks); inferential ones are semantic, slower, costlier, non-deterministic (LLM review for design intent, invented-API plausibility) — reserve them for what computation cannot decide.
- Make sensor output LLM-consumable: failure messages that name the rule, the offending location and the corrective action, so the agent self-corrects in-loop instead of escalating to a human for every red check.
- Shift left in order of cost: computational sensors inside the loop on every edit, inferential review at PR/task boundary, human review for intent, risk and irreversible actions — with approval gates the agent cannot bypass.
- Run the steering loop: every recurring failure class becomes a harness change (new guide, sharper sensor, scaffold) with an owner and a regression check; track first-attempt pass rate, self-correction rate, human interventions per task and escaped-defect rate to prove the harness is improving.
- Protect the signal: agents must not edit the sensors, tests or approval rules that judge them; version guides/sensors like code, review changes, and watch for guide bloat that taxes context and contradicts itself.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Agents / harness
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: invented APIs — guide: generated API index skill loaded on demand; computational sensor: type checker + import-boundary test fails in seconds with 'X does not exist; nearest real API is Y' message; inferential sensor: reviewer checks the call matches intent. Architecture violations get a structural test, not another paragraph in AGENTS.md. After two weeks first-attempt pass rises and human fixes per PR fall; remaining failures feed the next steering iteration.

The quantitative spine to state out loud is:

$$\text{placement score}=f(\text{owner},\text{change cadence},\text{testability},\text{blast radius})\qquad\text{hard limits}\in\text{code, never prompt}$$

Where a capability lives determines who can change it, how it is tested and what breaks when it is wrong; deterministic enforcement belongs in code, judgement in the model. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- **Prescriptive full harness up front** — when: For regulated/high-blast-radius work where failure classes are known in advance.
- **Reactive dial-adding** — when: Start minimal, add a control only after a named failure class repeats — cheaper, but needs failure telemetry from day one.

## Traps

- Answering every failure with more prompt text — guides have diminishing returns and context cost.
- Using an LLM judge for what a type checker decides deterministically in milliseconds.
- Letting the agent modify its own tests/guardrails to go green.
- Sensors whose output a human understands but the agent cannot act on, so self-correction never happens.

## Follow-ups

**1. Guide or sensor for a security rule?**
Both: guide states it, computational sensor/policy gate enforces it outside the model; never guide-only for safety.

**2. How do you keep guides from rotting?**
Version, owner, usage/failure telemetry, prune obsolete rules, test guide changes against a task suite like code.

**3. Where do skills fit?**
Guides with progressive disclosure: procedure + heuristics + constraints loaded when relevant, paired with sensors that verify the outcome.

**4. What metric shows the steering loop works?**
First-attempt pass, self-correction rate, interventions/task, escaped defects and cost/task trending together — not agent self-report.

## Closing

Instructions alone plateau: I would pair feedforward guides with computational-first sensors the agent can act on, reserve inferential review for semantics, and spend human effort steering the harness so the same failure stops recurring.

## Source & status

- Status: practice-style — practice-style, derived from the source post/talk; not claimed as asked at any company.
- Source: Gareth Hill post summarising Birgitta Böckeler (Thoughtworks) harness engineering for coding agent users (practice-style, derived; not claimed as asked) — https://www.linkedin.com/posts/gareth-hill-9443139_harness-engineering-for-coding-agent-users-activity-7454982777617281024-e4zQ

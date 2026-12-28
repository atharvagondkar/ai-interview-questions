---
title: 'Vendor A beats Vendor B on agent benchmarks — how much of that is the model, and how much is the harness?'
group: AI Product Manager
order: 247
---
# Vendor A beats Vendor B on agent benchmarks — how much of that is the model, and how much is the harness?

> Category: Evals / model selection · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Two vendors demo agents on your workflow. Vendor A scores 12 points higher, but runs a different scaffold: more retries, a verifier model, richer tool descriptions and a larger context budget. Your CFO wants to sign with A. How do you run a fair bake-off, what harness disclosure do you demand, and how do you decide what you are actually buying?

## Angle

Model gains are confounded by harness: demand a HarnessCard-style disclosure and ablate model vs scaffold before pricing the difference.. Strong answers separate the user outcome from the model behaviour, price the failure modes, and commit to a metric, a guardrail and a kill threshold before discussing roadmap. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Name the confound: agent = model + harness (loop, tools/skills, memory/context policy, protocols, verification, budgets, human oversight). A score without harness disclosure cannot be attributed to model intelligence.
- Demand a harness disclosure card per vendor: model/version, system prompt class, tool set and descriptions, retry/step/token budgets, verifier/judge use, context/compaction policy, memory, sandbox/permissions, human-in-loop points, and cost/latency per task at the reported score.
- Run a 2x2 where feasible: each model in a common reference harness, and each vendor's full stack as-shipped. The first cell prices the model; the second prices the product; the gap prices the scaffold you would have to build or rent.
- Hold task set, graders, budgets and stopping rules constant; report pass rate with intervals, cost per successful task, p95 latency, human interventions per task and failure taxonomy — not one headline number. Extra retries/verifier calls are a cost line, not free quality.
- Check transfer and lock-in: does the harness advantage survive your tools, your data permissions and your approval rules? Which assets (skills, memory, traces, evals) export if you leave, and what breaks on model swap?
- Decide on total cost of ownership: licence + inference multiplier from loop/verifier + integration/governance work + exit cost, against measured outcome lift on your slices, with a pilot gate and rollback trigger.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Evals / model selection
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: A 78% vs B 66% as-shipped. In a common harness A-model 64% vs B-model 63% (interval overlaps) — the 12-point gap is mostly scaffold: verifier + retries at 2.3x cost/task. Buying A is buying a harness; negotiate on export of skills/evals/traces and price the verifier, or build the verifier around B if your team can own it. Either is defensible; paying a model premium for scaffold is not.

The quantitative spine to state out loud is:

$$\text{placement score}=f(\text{owner},\text{change cadence},\text{testability},\text{blast radius})\qquad\text{hard limits}\in\text{code, never prompt}$$

Where a capability lives determines who can change it, how it is tested and what breaks when it is wrong; deterministic enforcement belongs in code, judgement in the model. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- **Buy best as-shipped stack** — when: When workflow fit and speed dominate and export/pilot gates protect you.
- **Standardise on own harness, swap models** — when: When multi-vendor leverage, governance and asset ownership dominate; you fund the scaffold team.

## Traps

- Comparing headline scores across different budgets, retries and graders as if they were model IQ.
- Letting vendors tune on your eval set, then reporting the tuned score as generalisation.
- Ignoring human interventions hidden inside an 'autonomous' score.
- Signing without export rights to skills, memory, traces and evals — the durable assets live in the harness.

## Follow-ups

**1. Vendor refuses harness disclosure — what do you do?**
Treat score as unattributable: require black-box pilot on your tasks with cost/intervention metering, contractual outcome gates, and price the opacity as risk.

**2. How do you detect benchmark-specific harness tuning?**
Held-out private slices, paraphrased tasks, tool-failure injection, budget caps; watch score collapse when retries/verifier are metered.

**3. When is buying the scaffold the right call?**
When time-to-value beats build cost and assets export; you are renting reliability engineering, so contract for it explicitly.

**4. What goes on the one-page bake-off report?**
2x2 results, intervals, cost/success, latency, interventions, failure classes, disclosure gaps, exit terms, recommendation with pilot gate.

## Closing

I would not sign on a 12-point headline until a disclosure card and a common-harness cell tell me whether I am buying intelligence or reliability engineering — and price whichever it is, including exit.

## Source & status

- Status: practice-style — practice-style, derived from the source post/talk; not claimed as asked at any company.
- Source: Melanie (Peiyao) Li cognitive-externalization post + Field Guide to Agent Harness Engineering (LinkedIn Pulse; practice-style, derived; not claimed as asked) — https://www.linkedin.com/posts/peiyaoli_aiagents-agentengineering-agentskills-activity-7455132092365074432-Zws0

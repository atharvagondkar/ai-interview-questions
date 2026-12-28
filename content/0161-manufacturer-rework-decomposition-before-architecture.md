---
title: Manufacturer rework: decomposition before architecture
group: Forward Deployed Engineering
order: 161
---
# Manufacturer rework: decomposition before architecture

> Category: Decomposition · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

A manufacturer says: 'Use AI to reduce rework on our line.' No scope, no data inventory, no agreed metric. Decompose this ambiguous brief: what do you ask, who must say yes, what do you measure first, and what first deliverable proves value in weeks — not quarters?

## Angle

The anti-dashboard test: workflow, decision and baseline before any model or architecture.

## Model solution — key points

- Refuse the solution-shaped brief politely: 'reduce rework' is an outcome, not a problem statement. Ask where rework is detected, who decides rework vs scrap vs pass, what it costs per incident, and which product lines/shifts dominate the numbers.
- Map the workflow by watching it: operators, inspectors, quality engineers, line supervisors — where exceptions actually happen, what data is captured at each step (sensors, MES, paper, tribal knowledge), and where the decision you're augmenting truly sits.
- Find who must say yes: plant manager (budget), quality head (acceptance criteria), IT/OT (data access, line safety), operators (adoption). A technically perfect system that quality won't sign or operators bypass is worth zero.
- Baseline before building: current rework rate by cause (Pareto it), detection lag, cost per reworked unit. If causes aren't coded today, the first deliverable may be instrumentation/taxonomy, not AI — say that plainly.
- Scope the first deliverable to one line, one dominant cause, weeks not quarters: e.g. vision/classification assist at the inspection point where cause #1 is detectable, human confirms, success = detection precision/recall plus rework-rate movement on that line vs a control line.
- Name the failure modes up front: label quality, lighting/line-speed constraints, OT network access, model drift as materials change, and the plain-software alternative (a sensor threshold or process fix) that might beat AI for cause #1.

## Worked example

Pareto shows 58% of rework cost from one defect type on one line, detected two stations late. First deliverable: camera + classifier at the earlier station, operator confirms flags, 4-week pilot. Detection recall 87% at 92% precision; rework from that cause falls 31% on the pilot line vs flat control line; scrap does not rise. Expansion decision uses those numbers, not a demo.

## Alternates — when each wins

- **Instrumentation-first engagement** — When cause data doesn't exist: deliver taxonomy + capture first, AI second — smaller, honest, trust-building.
- **Plain-software fix** — When a threshold/rule/process change beats ML on cost and reliability — recommend it and bank the credibility.

## Common traps

- Proposing a dashboard or a model in the first two minutes, before workflow and decision are understood.
- No baseline, so 'AI reduced rework' can never be proven or renewed.
- Ignoring OT/safety/line-speed constraints that kill factory deployments.
- Scoping all lines and all causes at once — a quarter-long programme with no early proof.

## Follow-ups

- **Operators say the real cause is a worn tool, not inspection. Now what?** — Believe the floor until data says otherwise; test the cheap fix, instrument it — FDE credibility comes from solving the problem, not selling AI.
- **Labels for defects barely exist. How do you start?** — Expert-labelled seed set from inspection, active learning on flagged units, weak labels from downstream rework records; measure label agreement.
- **Quality head demands zero missed defects. Negotiate?** — Precision/recall trade-off made explicit with costs: false alarms vs escapes; human-confirm design; agree the operating point in writing.
- **Data lives in OT systems IT won't expose. Path forward?** — Edge collection, read-only gateway, security review early; scope pilot to data you can legally/safely reach.
- **Pilot works on one line; plant wants all six next month. Risks?** — Line-to-line variation, retraining per line, support load; staged rollout with per-line acceptance metrics.
- **How do you hand this over so it survives your departure?** — Operator training, drift monitoring, retraining runbook, named owner on their side, agreed re-measurement cadence.

## Closing (60–90 seconds)

Workflow before architecture, baseline before building, one line and one cause before a programme. The first deliverable proves value in weeks or we've scoped it wrong.

## Source

Paraphrased from: Rehan Masood (LinkedIn): FDE loop structure — decomposition briefs e.g. manufacturer rework; ask workflow before architecture, who must say yes, scope first deliverable proving value in weeks (curated synthesis, practice prompt built from it) — [source post](https://www.linkedin.com/posts/rehan-masood-ai_forward-deployed-engineer-interview-loops-activity-7519872900191997952-i7ct)

---
title: Support system that auto-sends replies: workflow or agent?
group: AI Engineering
order: 182
---
# Support system that auto-sends replies: workflow or agent?

> Category: Agents / workflow vs agent · Difficulty: medium · Company: Not named in source · Status: single report

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

A support system reads an incoming email, checks the issue against policy, drafts a reply and sends it automatically. Is this an agent? Redesign it both as a deterministic workflow and as a goal-directed agent, and argue which version should run in production for customer support.

## Angle

Author-reported ed-tech AI Engineer interview question; company unnamed. Tests the autonomy distinction with production risk judgement.

## Model solution — key points

- Apply the definition test: if developers fixed the path (read, check, draft, send) and the model only fills steps, it is a workflow with LLM steps, however smart each step feels; calling it an agent adds no capability.
- It becomes an agent when given a goal such as 'resolve this issue' and discretion over the path: deciding whether to check warranty status, request photos, offer a replacement, escalate, or reply, in an order it chooses from observations.
- Design the workflow version for predictability: classify intent, retrieve policy, draft from approved templates with grounded facts, validate tone/compliance, auto-send only low-risk categories, and route everything else to humans with the draft attached.
- Design the agent version for coverage: goal, tools (order lookup, warranty check, refund/replacement actions), step and cost budgets, approval gates before irreversible or money-moving actions, and full trajectory logging for audit.
- Compare failure modes: the workflow fails narrowly and visibly (misclassification, wrong template); the agent can fail creatively (wrong tool sequence, over-promising, looping), so its eval and guardrail burden is much higher.
- Judge by risk and reversibility: auto-sending a wrong refund promise or policy statement has customer and legal cost, so autonomy should expand only where actions are reversible, verifiable and measured.
- Recommend the hybrid most teams should ship: deterministic workflow spine, LLM drafting and classification inside it, agent-like discretion only in bounded sub-tasks (information gathering), human approval for sends above a risk threshold.
- Measure before expanding autonomy: resolution rate, wrong-send rate, escalation quality, customer satisfaction and cost per resolved ticket, compared between workflow and agent versions on the same ticket mix.

## Worked example

Password-reset and order-status emails follow the workflow and auto-send safely at high accuracy. A damaged-item complaint needs warranty and photo checks: the bounded agent gathers evidence and proposes replacement, but a human approves before anything is promised. Resolution rises without giving the system unsupervised authority over money or policy exceptions.

## Alternates — when each wins

- **Copilot mode** — Use when trust is unproven: system drafts and gathers evidence, humans send; measure draft acceptance to earn automation.
- **Goal-directed agent with approval gates** — Use for complex multi-step resolutions where path discretion measurably beats the fixed workflow.

## Common traps

- Labelling any LLM pipeline an agent for marketing reasons.
- Auto-send with no risk tiering, validation or human escape hatch.
- Agent tools with refund/replacement authority and no approval gates.
- No trajectory logging, so wrong sends cannot be audited or learned from.
- Expanding autonomy before measuring the workflow baseline.

## Follow-ups

- **How do you decide which ticket categories may auto-send?** — Risk, reversibility and measured accuracy per category; start with informational replies, require approval for commitments, money or policy exceptions.
- **How do you evaluate the agent version fairly against the workflow?** — Same ticket mix and success definition: resolution, wrong-action rate, CSAT, escalation quality and cost per resolved ticket, including human review time.
- **What guardrails stop the agent over-promising to customers?** — Policy-grounded drafting, commitment detection, approval gates, tool permission limits and post-send sampling with rapid correction playbooks.
- **Where does memory of past tickets help and where does it hurt?** — Continuity on open issues helps; stale or cross-customer memory leaks context and privacy, so scope memory per customer and case with retention limits.
- **How do you handle a ticket the system cannot classify?** — Abstain and route to humans with retrieved context and a draft, rather than forcing a category; track abstention rate as a quality signal.
- **When would full agent autonomy be justified here?** — Low-risk, reversible actions with proven accuracy, tight budgets, complete auditability and a kill switch, expanded category by category from evidence.

## Closing (60–90 seconds)

Autonomy is a risk budget, not a label: keep the deterministic spine for predictable support work, grant discretion only where it measurably resolves more, and gate every irreversible promise.

## Source

Paraphrased from: Reena Patel — LinkedIn — [source post](https://www.linkedin.com/posts/reenapatelofficial_aiengineer-mlengineer-datascientist-activity-7489924680854994944-4a04)

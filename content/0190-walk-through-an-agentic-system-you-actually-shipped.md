---
title: Walk through an agentic system you actually shipped
group: Forward Deployed Engineering
order: 190
---
# Walk through an agentic system you actually shipped

> Category: Behavioural / system deep-dive · Difficulty: medium · Company: Google · Status: unverified claim

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Walk me through an agentic or ML system you built end to end: the customer/user problem, architecture, where the model decides vs where code decides, how you evaluated it, what broke in production, and what changed because of it.

## Angle

Depth probe: real builders can name failure modes, evals and numbers; demo builders name frameworks.

## Model solution — key points

- Lead with the problem and the baseline: whose workflow, what it cost before (time, error rate, money), and why an agent/ML system beat plain software — or where you deliberately chose plain software instead.
- Draw the architecture in layers: ingestion/data, retrieval/context, model calls, tools/actions, guardrails/validation, human review, observability. For each layer, one sentence on the key decision and the alternative you rejected.
- Be explicit about decision authority: what the model decides, what deterministic code decides, what a human approves — and how that boundary moved as trust/evidence grew.
- Evaluation story: offline set (how built, how big, what slices), online metrics, the metric that actually mattered to the customer, and one regression your evals caught before users did.
- Production failure story: the incident or silent degradation, how you detected it, root cause, fix, and the guardrail/eval added so that class of failure can't recur unnoticed.
- Close with outcome and honesty: measured change vs baseline, current limits, and what you'd rebuild differently — interviewers trust candidates who can name their system's weaknesses precisely.

## Worked example

Structure example: claims-triage agent, baseline 22 min/claim manual. Architecture: document extraction (deterministic OCR+rules) → retrieval over policy corpus → model proposes triage category + draft with citations → rules validate limits → human approves payouts above threshold. Eval: 400 labelled claims, category accuracy 91%, citation faithfulness 96%. Production break: a policy update silently stale-indexed for 3 days; detected by citation-age monitor added after; triage time fell to 6 min/claim, error rate halved.

## Alternates — when each wins

- **Smaller-scope honest version** — If your system was a pilot: say pilot, give pilot numbers, explain the production gap — honesty outranks inflation.
- **Non-agent ML system** — A shipped ML pipeline with evals/incidents beats an unshipped agent demo; same structure applies.

## Common traps

- Framework name-dropping ('we used LangChain + GPT') with no decisions, trade-offs or numbers.
- No baseline, so 'it works great' is unmeasurable.
- Claiming full autonomy when a human quietly reviewed everything — or the reverse.
- No failure story; real production systems all have one, and hiding it reads as inexperience.

## Follow-ups

- **Why an agent and not a workflow with two LLM calls?** — Decision points that genuinely need model judgement vs fixed steps; complexity must pay rent in measured outcomes.
- **How did you handle PII / customer data boundaries?** — Data residency, redaction, retention, access control, what never left the customer environment — specifics, not 'we were careful'.
- **Model provider ships a new version. Your move?** — Pin versions, run frozen eval suite against candidate, shadow traffic, staged rollout with rollback trigger.
- **What was your cost per task and how did you control it?** — Token/tool cost breakdown, routing/caching/compression levers, cost ceiling per outcome the customer accepted.
- **Where did users not trust the system, and what fixed it?** — Citations, confidence display, approval UX, error transparency — adoption is a design problem, not a model problem.
- **If you had to hand this to the customer's team tomorrow, what's ready and what's not?** — Runbook, evals, dashboards, on-call ownership vs tribal knowledge still in your head — the FDE handover test.

## Closing (60–90 seconds)

Problem, baseline, architecture with decision authority, evals, a real failure, measured outcome. If I can tell you exactly where my system is weak, you can trust what I say about where it's strong.

## Source

Paraphrased from: Aced (formerly Exponent) LinkedIn post, 2026-12-11: claimed Google FDE question — walk through agentic/ML system you built (Aced's claim, unverified) — [source post](https://www.linkedin.com/posts/aced-io_interviewprep-google-forwarddeployedengineer-activity-7537261240734105600-a9pn)

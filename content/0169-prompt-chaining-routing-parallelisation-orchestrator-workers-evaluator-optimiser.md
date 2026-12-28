---
title: Prompt chaining, routing, parallelisation, orchestrator-workers, evaluator-optimiser: pick the pattern
group: AI Engineering
order: 169
---
# Prompt chaining, routing, parallelisation, orchestrator-workers, evaluator-optimiser: pick the pattern

> Category: Agents / workflow patterns · Difficulty: medium · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

You are designing LLM features and must choose between simple workflows and autonomous agents. Explain the core workflow patterns — prompt chaining, routing, parallelisation, orchestrator-workers and evaluator-optimiser — give a concrete use case and failure mode for each, and say when a true agent loop is justified instead.

## Angle

Seed theme was ReAct vs deep agents, but no such post by this author was found; this is her post on Anthropic's Building Effective Agents patterns, attributed honestly. Tests pattern selection over agent hype.

## Model solution — key points

- Start from the simplest thing that works: a single well-prompted call with retrieval and examples beats a framework; add structure only when evals show a specific failure that structure fixes.
- Prompt chaining decomposes a task into sequential steps with checks between them (extract, then validate, then draft); it trades latency for accuracy and debuggability, and fails when an early step's error silently poisons later steps without a gate.
- Routing classifies the input and sends it to a specialised prompt, model or tool (billing vs technical support, small vs frontier model); it optimises cost and quality per class, and fails when the router misclassifies or classes drift.
- Parallelisation runs independent sub-tasks concurrently (sectioning a document, or voting across multiple samples); it cuts wall-clock latency and can raise reliability, and fails when sub-results conflict and no reconciliation rule exists.
- Orchestrator-workers lets a central model dynamically break a task into sub-tasks for worker models (research reports, multi-file code changes); it handles unpredictable scope, and fails through poor decomposition, duplicated work and runaway cost without budgets.
- Evaluator-optimiser loops generation through a critic against explicit criteria and revises (translation quality, code passing tests); it works when criteria are checkable, and fails when the evaluator is as weak as the generator or criteria are vague taste.
- Reserve autonomous agent loops (reason-act-observe cycles such as ReAct) for open-ended tasks where the steps cannot be pre-specified, tools must be chosen adaptively, and the environment gives feedback; bound them with step/cost limits, permissions and human approval for irreversible actions.
- Whatever the pattern, production needs the same spine: typed inputs/outputs between steps, tracing per step, evals per stage and end-to-end, fallbacks, and cost/latency budgets measured per successful task.

## Worked example

Support-ticket assistant: routing sends billing tickets to a policy-grounded chain and technical tickets to a retrieval-plus-diagnostics chain; within the technical chain, parallelisation searches docs and account history concurrently; an evaluator checks the draft reply cites the right policy before sending. No autonomous agent is needed because the steps are known in advance, which keeps cost and behaviour predictable.

## Alternates — when each wins

- **Single call plus retrieval** — Use as the default baseline for well-scoped Q&A and extraction; add patterns only against measured failures.
- **Full agent loop** — Use for open-ended research or operations tasks where steps genuinely cannot be pre-specified and feedback from tools drives the path.

## Common traps

- Reaching for a multi-agent framework before a single call plus retrieval has been evaluated.
- Using evaluator-optimiser loops with no objective criteria, so the loop churns.
- Orchestrator patterns with no budget, producing duplicated or endless sub-tasks.
- Routing without measuring router accuracy or handling low-confidence classes.
- Calling fixed workflows 'agents' and inheriting agent risk without agent benefit.

## Follow-ups

- **How does a ReAct-style loop differ from these workflows?** — The model interleaves reasoning and tool actions and chooses the next step from observations, rather than following a developer-defined path; power comes with compounding-error and cost risk.
- **When does parallel voting actually improve reliability?** — When errors are somewhat independent and you have a sound aggregation rule; correlated errors from the same prompt/model limit the gain, so vary prompts or models.
- **How do you evaluate a chained workflow?** — Per-step golden tests plus end-to-end task success, so you can see whether failures originate in extraction, routing or generation.
- **What guardrails belong on an autonomous agent?** — Least-privilege tools, step/time/cost budgets, approval gates for irreversible actions, sandboxing, full trajectory logging and a kill switch.
- **How do you decide between routing to a small model versus one frontier model?** — Measure quality per class on evals and cost per successful task; route only classes where the small model meets the bar, with fallback on low confidence.
- **What is the most common reason agent projects fail in production?** — Underspecified task and success criteria, no evals, and unbounded autonomy; the fix is narrower scope, workflow structure and measurement before more autonomy.

## Closing (60–90 seconds)

Patterns are a ladder of autonomy: climb only as high as the task's unpredictability requires, and keep budgets, evals and approval gates on every rung.

## Source

Paraphrased from: Sreevani Pedaballi — LinkedIn — [source post](https://www.linkedin.com/posts/sreevani-pedaballi-81736516_ai-agenticai-llm-activity-7461612132808413185-2rYu)

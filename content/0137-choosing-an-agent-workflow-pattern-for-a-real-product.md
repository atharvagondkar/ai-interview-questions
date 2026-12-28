---
title: Choosing an agent workflow pattern for a real product
group: AI Product Manager
order: 137
---
# Choosing an agent workflow pattern for a real product

> Category: Agents / architecture · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

You must automate a multi-step AI workflow. How do you choose between prompt chaining, routing, parallelisation, orchestrator–workers and evaluator–optimiser patterns?

## Angle

Start with the simplest pattern that fits the task shape; complexity must be bought with measured failure of the simpler design.

## Model solution — key points

- Characterise the task: fixed steps or open-ended, independent subtasks or sequential dependencies, one quality bar or iterative refinement.
- Prompt chaining for decomposable fixed sequences with a check between steps; routing when input types need different handlers/models.
- Parallelisation for independent subtasks or voting/sectioning; orchestrator–workers when subtasks cannot be known upfront.
- Evaluator–optimiser when quality criteria are clear and iteration measurably improves output (draft → critique → revise).
- For each pattern, state failure modes, latency/cost profile, observability needs and where a human approves.
- Prototype the simplest candidate, eval on real cases, and only escalate pattern complexity against a named failure class.
- Keep interfaces boring: typed inputs/outputs, retries with idempotency, and traces per step so the workflow is debuggable.

## Worked example

Illustrative: classifying and drafting support replies = routing (billing vs technical) plus chaining (classify → retrieve → draft → check); open-ended research reports may justify orchestrator–workers with an evaluator pass.

## Alternates — when each wins

- **Single call with good context** — If one well-prompted call passes evals, ship it — patterns are means, not milestones.
- **Human-in-the-loop workflow** — Automate drafting/checking, keep humans deciding where accountability sits.

## Common traps

- Starting with multi-agent orchestration because it sounds advanced.
- No eval comparing patterns, so complexity is unfalsifiable.
- Evaluator loops with vague criteria that polish style while facts rot.
- Ignoring compounding error: each added step multiplies failure probability.

## Follow-ups

- **When do you need a true autonomous agent instead?** — When steps cannot be pre-specified and the environment feedback must steer behaviour — with tight guardrails.
- **How do you cost a pattern before building?** — Estimate calls per task × tokens × model price, plus retry/loop rates from a spike prototype.
- **Guardrails per pattern?** — Input/output validation, tool allow-lists, step budgets and human approval at irreversible actions.
- **Latency-sensitive workflow?** — Parallelise, route simple cases to small models, cache; avoid evaluator loops on the hot path.
- **How do you test workflow changes?** — Golden task set with per-step and end-to-end scoring in CI.
- **Vendor framework vs plain code?** — Plain code until orchestration needs prove a framework; avoid lock-in for basic chaining/routing.

## Closing (60–90 seconds)

I would match pattern to task shape, prototype the simplest fit, and escalate only against measured failures — simple workflows with evals and guardrails beat impressive architectures that nobody can debug.

## Source

Paraphrased from: Sreevani Pedaballi (LinkedIn post summarising Anthropic 'Building Effective Agents' patterns; curated concept, paraphrased as a question) — [source post](https://www.linkedin.com/posts/sreevani-pedaballi-81736516_ai-agenticai-llm-activity-7461612132808413185-2rYu)

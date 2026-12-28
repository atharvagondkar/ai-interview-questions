---
title: LLM bill went from $20K to $250K a month while quality stayed flat
group: AI Engineering
order: 158
---
# LLM bill went from $20K to $250K a month while quality stayed flat

> Category: Inference / cost forensics · Difficulty: hard · Company: Not named in source · Status: unverified claim

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Your monthly LLM spend has risen from about $20K to $250K with no measurable quality improvement. Forensically find where the money goes and design a cost-reduction plan that protects quality, with the metrics you would watch to prove it worked.

## Angle

Author discloses questions are compiled from public info and rephrased, so status is unverified claim and no company is attributed. Tests cost forensics over generic 'use a smaller model' answers.

## Model solution — key points

- Instrument cost per request before cutting: tokens in/out, model, feature, tenant, retries and agent steps per successful task, because a 12x bill with flat quality usually hides a specific leak, not uniform growth.
- Hunt the usual leaks: unbounded agent loops and retries, full-history prompts growing per turn, oversized retrieved context, verbose tool schemas on every call, reasoning tokens on trivial tasks, and traffic growth or abuse from a few tenants.
- Separate price, volume and mix: decompose the increase into more requests, more tokens per request, and shift toward pricier models; each cause has a different fix and a different owner.
- Route by difficulty: classify tasks so simple, high-volume work goes to small/cheap models and only hard cases reach frontier models, with fallback on low confidence and quality measured per route.
- Cache aggressively where correctness allows: prompt/prefix caching for stable system prompts and tool definitions, semantic caching for repeated questions with freshness controls, and result caching for deterministic tool calls.
- Shrink tokens structurally: retrieve fewer, better chunks, summarise history, trim tool schemas, cap output length by task, and use batch APIs for non-urgent workloads at lower unit prices.
- Put budgets in the product: per-tenant and per-feature spend caps, agent step/token limits, alerts on cost-per-successful-task anomalies, and unit-economics dashboards reviewed like reliability metrics.
- Prove quality held: A/B or shadow-compare each cut on the eval suite and live acceptance metrics, rolling out gradually; a cheaper system that quietly answers worse is a quality incident, not a saving.

## Worked example

Forensics show requests grew 2x, but tokens per request grew 4x: agent retries tripled after a tool change and history is appended unbounded. Fixes: retry caps with backoff, rolling-summary memory, routing 70% of simple tasks to a small model, prefix caching of tool schemas, and batch processing for nightly jobs. Cost per successful task falls back near the original level while eval scores and acceptance rates stay within noise.

## Alternates — when each wins

- **Distillation to a small specialist model** — Use for a narrow, high-volume task with abundant logged examples: train/serve small, keep frontier fallback for hard cases.
- **Batch-first redesign** — Use when latency allows: move offline workloads to batch pricing and reserve real-time spend for interactive paths.

## Common traps

- Cutting model quality globally before finding the actual leak.
- Reporting total spend without cost per successful task.
- Semantic caching stale answers in a domain where freshness matters.
- No per-tenant attribution, so one abuser looks like product growth.
- Declaring victory on spend while quality silently degrades.

## Follow-ups

- **A vendor claims 95% accuracy but users report errors. How do you build the eval framework?** — Define accuracy on your distribution with a golden set, slice by category, calibrate judges against humans, and reconcile vendor conditions with production traffic.
- **When does self-hosting beat API pricing?** — Sustained high utilisation, predictable workloads and residency needs, after honestly costing GPUs, operations and quality gaps.
- **How do you price an AI feature so margins survive scale?** — Model cost per successful task by segment, set usage tiers/caps, route cheaply by default, and revisit pricing as model prices move.
- **What cost signals belong in alerts?** — Cost per successful task, tokens per request by feature/tenant, retry rates and agent steps, with anomaly thresholds tied to budgets.
- **How do reasoning models change cost planning?** — Thinking tokens are variable and can dominate; set effort budgets per task type and measure quality gained per reasoning token.
- **How do you stop one tenant bankrupting the feature?** — Per-tenant quotas, rate limits, fair-use tiers and graceful degradation, designed before the incident.

## Closing (60–90 seconds)

A 12x bill with flat quality is a forensics problem: attribute cost per successful task, fix the leak, route and cache structurally, and prove quality held on evals.

## Source

Paraphrased from: Ketan Sagare — LinkedIn — [source post](https://www.linkedin.com/posts/ketan-sagare-15b4a9157_asked-for-a-senior-genai-engineer-role-at-activity-7532995575466573824-FhK3)

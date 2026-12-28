---
title: Prioritising AI investments across a roadmap
group: AI Product Manager
order: 168
---
# Prioritising AI investments across a roadmap

> Category: AI strategy · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Leadership wants AI everywhere. How do you prioritise which AI investments to fund this year, and which to explicitly defer or kill?

## Angle

Prioritise by user pain × AI-fit × defensibility, sequenced by data/eval readiness — not by demo appeal.

## Model solution — key points

- Inventory candidate use cases with the user pain, frequency, current workaround cost and owner; kill solutions looking for problems.
- Score AI-fit honestly: is the task probabilistic, language/vision-heavy and tolerant of review — or deterministic work rules already solve?
- Check readiness: data access/quality, eval set feasibility, integration surface, compliance path and a team that can operate it.
- Estimate value and full cost: build, inference at scale, human review, support and risk — cost per successful task, not per token.
- Sequence a portfolio: quick wins that build eval/data muscle, one or two differentiating bets, and explicit defer/kill list with reasons.
- Set stage gates: prototype eval bar → pilot outcome bar → scale economics bar, with kill criteria agreed upfront.
- Revisit quarterly as model capability/prices move; yesterday's defer may become today's obvious build.

## Worked example

Illustrative: support-draft copilot (high volume, reviewable, data ready) funds first; autonomous pricing agent (high risk, no eval ground truth) defers despite executive excitement.

## Alternates — when each wins

- **Platform-first** — When many use cases share data/eval needs, a thin platform first accelerates all of them.
- **Single flagship bet** — When differentiation requires depth, concentrate instead of sprinkling.

## Common traps

- Funding by demo wow-factor or competitor announcements.
- Ignoring inference/review operating costs in the business case.
- No eval readiness, so 'success' will be argued from anecdotes.
- Spreading thin across ten pilots with no path to production ownership.

## Follow-ups

- **CEO's pet AI project scores low — handle how?** — Show scoring, propose a time-boxed spike with kill criteria, and protect the portfolio's top bets.
- **Build vs buy for each bet?** — Buy commodity capability, build where data/workflow differentiation lives; revisit as vendors move.
- **How do you value platform investments (evals, data)?** — As multipliers on every use case; fund a minimum viable platform tied to first launches.
- **Risk/compliance veto late in pilot?** — Bring legal/security into scoring at intake, not at launch review.
- **What metric proves the portfolio works?** — Adopted task outcomes and net value after operating cost, per bet and in aggregate.
- **When do you kill a launched AI feature?** — Usage, quality or unit economics below pre-set floors after a fair iteration window.

## Closing (60–90 seconds)

I would fund by pain, AI-fit, readiness and full operating cost, sequence wins that build capability, and publish the defer/kill list — strategy is what you refuse as much as what you build.

## Source

Paraphrased from: Anand Sagar (LinkedIn post with AI PM frameworks for eight questions; curated, paraphrased) — [source post](https://www.linkedin.com/posts/anandsagartech_aipm-productmanagement-interviewprep-activity-7474734548908523520-TNB2)

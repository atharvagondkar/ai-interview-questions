---
title: Users say the AI feels stupid: where do you look first?
group: AI Product Manager
order: 187
---
# Users say the AI feels stupid: where do you look first?

> Category: Trust / quality · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Usage is growing but users keep saying the AI feels 'stupid'. No single metric is obviously broken. How do you investigate, and what do you fix first?

## Angle

'Stupid' is a symptom bundle: decompose it into wrong, slow, forgetful, tone-deaf or overconfident before touching the model.

## Model solution — key points

- Collect verbatim complaints and session replays; tag each 'stupid' moment by type: factual error, ignored context, repeated question, bad format, latency, refusal, or tone.
- Quantify each tag's frequency and severity, and correlate with segment, task, input length, language and model/prompt version.
- Check expectation mismatch: marketing/onboarding may promise an expert while the product delivers a draft assistant — sometimes the fix is positioning and affordances, not the model.
- Audit the boring layers first: stale retrieval, truncated context, lost conversation state, wrong tool routing, and UI that hides sources or next actions.
- Reproduce the top failure classes in an eval set so fixes are measured, then rank fixes by user-visible impact per engineering week.
- Close the loop visibly: acknowledge, show sources/uncertainty, offer edit/retry/undo, and tell users what changed — perceived intelligence includes recoverability.

## Worked example

Illustrative: tagging 200 complaints might show 45% are 'it forgot what I said' (context truncation), 25% slow first token, only 15% truly wrong facts — so context handling and streaming beat a model upgrade.

## Alternates — when each wins

- **Expectation reset** — When capability is fine but promise is inflated, fix onboarding, examples and empty states first.
- **Model swap** — Only after failure tags prove reasoning/knowledge limits dominate and evals show the new model fixes those classes.

## Common traps

- Immediately upgrading the model, the most expensive and least diagnosed lever.
- Averaging satisfaction scores instead of reading failure verbatims.
- Fixing factual accuracy when the complaint is latency, memory or tone.
- Adding features to compensate for a broken basic loop.

## Follow-ups

- **Satisfaction is flat but complaints rise — why?** — Mix shift: new segments/tasks, higher expectations, or power users hitting limits; segment before concluding regression.
- **How do you separate model limits from product bugs?** — Replay failing sessions with full context/tools manually; if a human with the same inputs succeeds, it is product/context, not raw capability.
- **What metric replaces 'feels stupid'?** — Task completion without edit/retry, repeat-question rate, override rate, and tagged complaint rate per 1k sessions.
- **Users want it to just know their data — response?** — Scope integrations/permissions explicitly; silent overreach trades trust for magic.
- **When is a smaller, faster model the fix?** — When latency/verbosity drives the perception and quality delta on your eval set is negligible.
- **How do you report progress to leadership?** — Failure-class burn-down with user-visible examples, not only aggregate accuracy.

## Closing (60–90 seconds)

I would treat 'stupid' as unlabelled data: tag it, count it, reproduce it, then fix the largest user-visible class first — which is often memory, latency or expectations, not raw model IQ.

## Source

Paraphrased from: Product Faculty (LinkedIn post, curated 15 AI PM questions with answer hints; paraphrased) — [source post](https://www.linkedin.com/posts/product-faculty_ai-interviews-productmanager-activity-7493339736514695168-5Txo)

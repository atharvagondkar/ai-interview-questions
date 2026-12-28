---
title: Offline evals improve but user satisfaction falls: ship or not?
group: AI Product Manager
order: 202
---
# Offline evals improve but user satisfaction falls: ship or not?

> Category: Evals / launch decisions · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your new model/prompt version improves offline eval scores — retrieval metrics, faithfulness, judge scores all up — but in a limited rollout, user satisfaction and task completion fall. The team is split. Do you ship, roll back, or something else? Walk through your decision.

## Angle

This is a measurement-validity question disguised as a ship decision. The interviewer wants to see whether you worship the offline number or interrogate what each signal actually measures, find the mechanism behind the divergence, and only then decide — with a pre-committed rule for next time.

## Model solution — key points

- **Do not ship on the offline score, and do not panic-roll-back on vibes: first verify both signals.** Check the online read for artefacts: sample size and significance, novelty effects, traffic mix shift, a concurrent latency or UI change, satisfaction-survey sampling bias (only unhappy users respond). Check the offline gain the same way: paired comparison on identical cases, confidence intervals, per-slice results rather than one average.
- **Name the possible mechanisms; each implies a different decision.** (1) Eval set no longer represents production — stale golden cases, missing new intents. (2) The metric rewards the wrong thing — faithfulness up because answers got shorter and safer, but completeness and usefulness fell; correct-but-unhelpful. (3) Judge bias — longer, more confident answers score higher offline while users experience them as bloated or wrong. (4) A slice regression hides inside the average — head queries improve, a high-value segment collapses. (5) Non-quality regression — latency, tone, formatting or refusal rate changed alongside quality.
- **Go read actual failures before arguing about aggregates.** Pull production traces where users corrected, regenerated, escalated or rated down, and compare old versus new behaviour on those exact inputs. A dozen concrete divergences usually identify the mechanism faster than another dashboard. Classify them: retrieval, grounding, completeness, tone, refusal, latency.
- **Segment the online drop.** By intent, user cohort, language, device, query difficulty and new versus returning users. A satisfaction fall concentrated in one segment with a clear cause is a fix-and-retry; a broad-based fall in task completion is a stop signal even if evals glow.
- **Weight signals by proximity to user value.** Task completion and repeat usage are closer to value than judge scores; satisfaction ratings are closer than retrieval precision. Offline evals are a proxy you built — when proxy and outcome disagree, the outcome wins by default and the proxy goes on trial.
- **Decide with a staged, reversible move.** Typical answer: hold rollout at current exposure (or roll back if harm is severe or in a high-stakes slice), fix the identified mechanism, add the production failures to the golden set so the eval can see this class next time, then re-test. Shipping wider while investigating converts users into your debugging tool.
- **Repair the eval system as part of the decision, not as an afterthought.** Add the missing slice or criterion (completeness, usefulness), recalibrate the judge against the dissatisfied cases, and set a launch rule: offline gain plus online non-inferiority on task completion, per key segment, before full rollout.
- **Communicate the decision as a rule, not a mood.** Tell stakeholders which signal governed, what mechanism explained the divergence, what evidence would change the decision, and when you will re-read. This protects the team from relitigating every launch by anecdote.

## Worked example

Hypothetical worked example (illustrative numbers only): offline faithfulness rises 0.86 → 0.91 and judge pass rate 84% → 88% on 800 golden cases. In a 10% rollout, task completion falls 71% → 66% and thumbs-down rate rises 40%. Reading 60 dissatisfied traces shows the new version answers with tightly grounded but partial responses — it cites correctly, then stops before the step users needed, and refuses more borderline questions. Faithfulness improved precisely because the model now says less. Decision: hold at 10%, do not ship; add a completeness criterion and borderline-refusal slice to the golden set (the old set had neither), tune the prompt for answer-then-caveat instead of refuse, and re-run. The offline eval was not lying about faithfulness; it was silent about usefulness, and silence read as success.

## Alternates — when each wins

- **Ship despite the satisfaction dip** — Wins only with evidence the dip is an artefact or transient: underpowered sample, survey bias, novelty effect with task completion and retention intact, and a pre-agreed re-read date with rollback trigger.
- **Full immediate rollback** — Wins when harm is concentrated in a high-stakes slice (money, health, safety, regulated answers) or task completion falls broadly; investigation continues offline, not on users.
- **Ship to a segment, hold elsewhere** — Wins when segmentation shows clear benefit for one cohort and harm for another, and routing by cohort is technically and ethically clean.

## Common traps

- Averaging the two signals into "mixed results" and shipping on deadline pressure.
- Dismissing user dissatisfaction as anecdotal while treating judge scores as objective.
- Checking only headline eval averages, missing the regressed slice.
- Fixing the prompt without fixing the eval set that failed to catch the problem.
- No pre-committed rollback trigger, so the decision becomes political.

## Follow-ups

- **What if satisfaction falls but task completion and retention rise?** — Pointer: users may dislike a change that works (stricter refusals, shorter answers); segment, read traces, and decide which outcome the product promises.
- **How large must the online drop be before you act?** — Pointer: pre-commit thresholds tied to baseline variance and harm severity; high-stakes slices act on smaller, faster signals.
- **Your golden set is only 200 cases. How much do you trust the offline gain?** — Pointer: compute the interval; at that size a 3-point gain can be noise — paired analysis and more cases before it gates anything.
- **The judge was calibrated six months ago. Does that matter?** — Pointer: yes — recalibrate against current dissatisfied cases; judge drift is a prime suspect in divergence.
- **Engineering says users just hate change. How do you test that?** — Pointer: holdout cohort over time, task completion rather than ratings, and trace-level evidence of actual failure.
- **What launch rule do you write down afterwards?** — Pointer: offline per-slice bars plus online non-inferiority on completion for key segments, with named rollback triggers and an owner.

## Closing (60–90 seconds)

"When offline evals and users disagree, users win by default and the eval goes on trial. First I would verify both signals — significance, mix shift, survey bias — then read the actual dissatisfied traces to find the mechanism: usually the metric rewarded saying less, or a slice regressed inside a rising average, or the judge drifted. I would hold or roll back depending on harm severity, fix the cause, and — critically — add those production failures to the golden set so the eval can see this failure class next time. Then re-test under a written launch rule: offline per-slice bars plus online non-inferiority. Shipping on a proxy that just proved it can miss user harm is how teams lose trust."

## Source

Paraphrased from: Sanidhya Charan Srivastava — LinkedIn — [source post](https://www.linkedin.com/posts/sanidhya-charan-srivastava-9aaab6215_you-will-see-80-of-questions-in-next-ai-activity-7474737187314429952-LNdL) — practice-style diagnostic question on metrics versus satisfaction; the solution above is original.

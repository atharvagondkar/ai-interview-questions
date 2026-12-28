---
title: 90% accurate: is that good enough to launch?
group: AI Product Manager
order: 130
---
# 90% accurate: is that good enough to launch?

> Category: Evals / launch decision · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Your AI feature is measured at 90% accuracy. The team wants to launch. How do you decide whether that is good enough, and what would you check before saying yes?

## Angle

Accuracy is a headline, not a decision: interrogate the failing 10% by harm, detectability and reversibility.

## Model solution — key points

- Define the unit of correctness first: per answer, per field, per completed task — and who judged it, on what sample, versus what human baseline.
- Slice the 10% failures: severity, affected segment, concentration in high-value or vulnerable users, and whether errors are random or systematic.
- Classify each failure by detectability (will the user/system notice?) and reversibility (can it be undone, appealed, corrected cheaply?).
- Set launch gates per slice, not one global number: e.g. zero tolerance for irreversible/harmful errors, higher bar for autonomous actions than for drafts a human reviews.
- Design the safety net: confidence-based abstention, human review queue, undo, citations/source display, and a kill switch with a named owner.
- Stage the rollout (internal → small cohort → ramp) with pre-registered guardrail metrics, error-budget burn alerts and a rollback trigger agreed before launch.
- Price the residual error: expected cost of the 10% (support, refunds, churn, liability) versus value of launching now versus waiting for the next model/prompt iteration.

## Worked example

Illustrative: a support-drafting copilot at 90% field accuracy can ship if agents review every draft and errors are typos; the same 90% auto-sending refund decisions cannot, because 1 in 10 wrong refunds is irreversible money loss concentrated in angry customers.

## Alternates — when each wins

- **Ship as draft-only** — When errors are cheap if a human reviews, launch with review and earn autonomy with data.
- **Delay for a targeted fix** — When failures cluster in one fixable class, a short delay beats a broad launch plus remediation.

## Common traps

- Treating 90% as intrinsically good or bad without a human/process baseline.
- Averaging away concentrated harm in a small segment or rare-but-severe failure class.
- Launching on offline accuracy with no online guardrails, abstention path or rollback trigger.
- Letting the demo set (easy cases) stand in for production distribution.

## Follow-ups

- **What if accuracy is 90% overall but 60% for one language/segment?** — Gate per segment; ship where the bar is met, hold or add human review where it is not, and say so explicitly.
- **How large and representative must the eval set be?** — Power it for the decision: enough cases per critical slice to bound the severe-error rate, refreshed from real traffic, not only curated examples.
- **Who signs off on residual risk?** — Name an owner per risk type (product, legal/safety, support ops) with the accepted error budget written down.
- **Accuracy improves to 95% but errors become less detectable — ship?** — Detectability can dominate: undetectable errors need stronger abstention/audit even at higher accuracy.
- **What do you monitor in week one?** — Task success, override/edit rate, abstention rate, severe-error reports, latency/cost, and slice-level drift versus the eval set.
- **When do you roll back?** — Pre-commit thresholds (severe-error rate, guardrail breach, support spike) so rollback is execution, not debate.

## Closing (60–90 seconds)

I would not launch on 90% alone. I would launch when the failing 10% is understood, bounded, detectable or reversible, gated per slice, and monitored with a rollback trigger we agreed before users arrived.

## Source

Paraphrased from: Product Faculty (LinkedIn post, curated 15 AI PM questions with answer hints; paraphrased) — [source post](https://www.linkedin.com/posts/product-faculty_ai-interviews-productmanager-activity-7493339736514695168-5Txo)

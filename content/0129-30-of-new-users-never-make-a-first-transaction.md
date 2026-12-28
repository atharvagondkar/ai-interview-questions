---
title: 30% of new users never make a first transaction
group: Product Manager
order: 129
---
# 30% of new users never make a first transaction

> Category: Growth / activation · Difficulty: medium · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Thirty percent of new users sign up but never complete a first transaction. How do you diagnose and fix it?

## Angle

Activation failure is usually trust, friction or intent mismatch — segment by where each cohort stops before prescribing notifications.

## Model solution — key points

- Define activation precisely (first successful transaction within X days) and cohort by acquisition channel, intent signal and user type.
- Funnel the journey: sign-up → verification/KYC → funding/payment method → first transaction attempt → success; find the largest leak.
- Separate cannot (verification failures, payment declines), will not (trust, fees, no need yet) and forgot (no trigger) — fixes differ completely.
- Interview/survey non-activators and watch session replays; check whether marketing promised something the product does not deliver.
- Test fixes in order of leak size: simplify verification, transparent fees, assisted first transaction, timely reminders tied to their stated goal.
- Measure 7/30-day first-transaction rate versus control, plus downstream retention and support/fraud guardrails — activation that churns is vanity.

## Worked example

Illustrative: if most drop at KYC document upload on low-end Android, a guided capture flow beats reminder notifications; if they drop at fee disclosure, transparency or a first-transaction waiver test beats both.

## Alternates — when each wins

- **Assisted activation** — Human/agent-assisted first transaction for high-value or low-literacy segments.
- **Intent-based onboarding** — Branch onboarding by stated goal so the first transaction is personally meaningful.

## Common traps

- Blasting notifications at users blocked by verification or trust.
- Treating all non-activators as one segment with one cause.
- Optimising first transaction while ignoring fraud, support cost and 30-day retention.
- Adding incentives before fixing a broken funnel step.

## Follow-ups

- **Incentive brings activation but no retention?** — You bought transactions, not users; tie incentives to repeat behaviour or remove them.
- **Verification is legally required and slow?** — Set expectations, save-and-resume, status visibility and assisted channels.
- **Channel quality differs wildly?** — Fix targeting/promise upstream; activation work cannot rescue wrong-intent traffic.
- **How many reminders is too many?** — Test cadence with opt-out and complaint guardrails; relevance beats frequency.
- **First transaction succeeds but second never happens?** — Activation definition was too shallow; move the aha moment to repeat value.
- **What do you ship this week?** — Instrumentation and the top leak fix as an experiment, not a roadmap of guesses.

## Closing (60–90 seconds)

I would segment non-activators by where and why they stop, fix the largest leak first, and judge by retained transacting users — not by reminder clicks or bought first transactions.

## Source

Paraphrased from: Adenike Olatunbosun (LinkedIn worked product-sense example using the CIRCLES framework; paraphrased) — [source post](https://www.linkedin.com/posts/adenike-olatunbosun-27b384237_productmanager-interview-pmjobs-activity-7469702039426756608-mUM_)

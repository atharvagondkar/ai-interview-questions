---
title: Core conversion dropped 12% overnight
group: Product Manager
order: 140
---
# Core conversion dropped 12% overnight

> Category: Metrics / RCA · Difficulty: medium · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Your core conversion metric dropped 12% overnight. Walk through your first hours: what do you check, in what order, and what do you communicate?

## Angle

Sudden means system until proven behavioural: validate data, isolate blast radius, then trace the funnel.

## Model solution — key points

- Validate: tracking pipeline, definition or schema changes, bot filtering, timezone/reporting artefacts and whether revenue/orders corroborate the drop.
- Isolate blast radius: platform, app version, geography, channel, payment method, new vs returning — a concentrated drop points to a release or integration.
- Check recent changes: deploys, experiments, pricing, payment-gateway incidents, third-party outages and marketing mix shifts.
- Trace the funnel step by step to find where conversion actually breaks; inspect error rates and latency at that step.
- Mitigate fast if a cause is identified: rollback, feature-flag off, failover payment route — with an owner and a verification metric.
- Communicate in cadence: what is known, impact estimate, what is ruled out, next update time — no speculation dressed as findings.

## Worked example

Illustrative: if the drop is Android-only, starts at a release hour and concentrates at payment, you rollback or hotfix that build; a sitewide gradual slide would send you to demand/mix analysis instead.

## Alternates — when each wins

- **Incident mode** — Sudden concentrated drop: mitigate first, root-cause in parallel.
- **Analysis mode** — Gradual diffuse drop: cohort/mix analysis before touching the product.

## Common traps

- Theorising about user behaviour before checking tracking and releases.
- Averaging across platforms and missing a single-version bug.
- Waiting for perfect root cause before mitigating a clear release-correlated break.
- Silent stakeholders: no impact estimate or update cadence.

## Follow-ups

- **Tracking broke but business is fine — prove it?** — Corroborate with orders/revenue from independent systems and raw event counts.
- **Experiment was running — culprit?** — Check assignment integrity and segment results; stop the test if harm is clear.
- **Payment gateway degraded?** — Failover routing, retry logic and user messaging; measure authorisation rate by gateway.
- **Drop is real and behavioural?** — Mix, seasonality, competitor or pricing causes; shift from incident mode to analysis with cohorts.
- **When do you rollback vs fix forward?** — Blast radius and fix confidence: rollback when user harm is ongoing and the fix is unproven.
- **Post-incident follow-up?** — Blameless review, alerting on step-level conversion by version, and canary discipline.

## Closing (60–90 seconds)

I would validate the data, isolate the blast radius, trace the funnel and mitigate release-correlated breaks fast — while telling stakeholders what is known, ruled out and next.

## Source

Paraphrased from: Anubhav Goyal (LinkedIn post with a worked answer structure for a conversion-drop question; paraphrased) — [source post](https://www.linkedin.com/posts/anubhav-goyal11_our-core-conversion-metric-dropped-by-12-activity-7513093761208602624-Bsur)

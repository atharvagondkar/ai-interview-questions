---
title: Precision vs recall when the AI flags fraud
group: AI Product Manager
order: 167
---
# Precision vs recall when the AI flags fraud

> Category: Fintech / metrics · Difficulty: hard · Company: Not named in source (author's own AI PM interview loops, US companies) · Status: single report

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

You own an AI system that flags transactions as fraudulent. How do you choose between precision and recall, set the operating threshold, and explain the trade-off to risk and growth stakeholders?

## Angle

The threshold is a business decision in statistical clothing: price a false positive against a false negative, per segment.

## Model solution — key points

- Define the decision the score drives: auto-block, step-up verification, manual review, or allow — each action has a different error cost, so one threshold rarely fits all.
- Price both errors: false negative = fraud loss + chargebacks + regulatory exposure; false positive = lost good customer, support cost, insult rate and churn.
- Use tiered thresholds: high score auto-block, middle band step-up/review, low allow — and size the review queue to analyst capacity and SLA.
- Segment thresholds by amount, channel, geography and customer tenure; a $5 first transaction and a $5,000 wire should not share one cut-off.
- Watch base rates: at 0.1% fraud prevalence even 99% specificity floods you with false positives, so report precision at operating volume, not just AUC.
- Monitor drift and adversarial adaptation: fraudsters probe thresholds, so retrain/recalibrate on fresh labels and delayed chargeback outcomes.
- Align stakeholders on one objective: expected net loss (fraud + friction) with guardrails on approval rate and complaint rate.

## Worked example

Illustrative maths: if a false negative costs $200 on average and a false positive costs $20 in lost margin/support, you accept roughly ten false alarms per caught fraud at the margin — the threshold follows from that ratio, not from maximising accuracy.

## Alternates — when each wins

- **Step-up-first design** — Prefer verification over blocking when friction is cheaper than loss, shifting the precision/recall frontier.
- **Value-based thresholds** — Let transaction value and customer lifetime value set the cut-off dynamically.

## Common traps

- Optimising accuracy or AUC instead of expected monetary loss.
- One global threshold across amounts, segments and actions.
- Ignoring review-queue capacity, so the middle band becomes a rubber stamp or a backlog.
- Forgetting delayed labels: today's 'good' transactions may charge back in 60 days.

## Follow-ups

- **Growth wants approval rate up 2 points — response?** — Show the fraud-loss and review-cost price of those 2 points by segment; trade explicitly, maybe via step-up instead of allow.
- **Precision collapses after a marketing launch — why?** — Base-rate and mix shift: new traffic changes prevalence; recalibrate thresholds per cohort.
- **How do you evaluate a new model?** — Net-loss simulation on held-out, time-split data at fixed review capacity, plus shadow mode before enforcement.
- **Explainability for blocked users?** — Reason codes, appeal path and fast human review for high-value customers; never reveal exact thresholds.
- **When is recall worth almost any precision cost?** — Regulated/high-severity fraud (e.g. account takeover) where one miss dwarfs friction costs.
- **What breaks first at 10x volume?** — Review capacity and label latency; automate the confident bands and protect analyst time for ambiguous cases.

## Closing (60–90 seconds)

I would not pick precision or recall in the abstract. I would price both errors per segment, tier the actions, and set thresholds that minimise expected net loss within approval-rate and review-capacity guardrails.

## Source

Paraphrased from: Mansi R. (LinkedIn post reporting questions from her own AI PM interviews; paraphrased) — [source post](https://www.linkedin.com/posts/mansi-r-6a4115169_i-recently-interviewed-for-ai-product-manager-activity-7536663495455449088-Xjml)

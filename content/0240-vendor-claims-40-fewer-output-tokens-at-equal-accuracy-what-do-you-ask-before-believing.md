---
title: 'Vendor claims 40% fewer output tokens at equal accuracy: what do you ask before believing?'
group: AI Engineering
order: 240
---
# Vendor claims 40% fewer output tokens at equal accuracy: what do you ask before believing?

> Category: Coding agents / evals · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A coding-agent adapter vendor claims 40% fewer output tokens at equal accuracy. Interrogate conditioning, cost per solved task, intervals, baselines and failure costs before adoption.

## Angle

Commonly-solved conditioning, unconditional cost per solved, paired intervals. Strong answers specify state, idempotency, negative tests and observability, and prove the mechanism against denied, duplicated and adversarial cases — not only the happy path. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Conditioning: tokens measured on all tasks or only commonly-solved subset? Tasks adapter newly loses are expensive retry/escalation cases excluded from efficiency numerator.
- Unconditional metric: total cost per solved task = input+cache+output+tool+time+retries+human escalation ÷ tasks passed; failed attempts often burn step/token caps.
- Accuracy evidence: n tasks×attempts, avg@k vs pass@k/pass^k, paired per-task intervals — at n≈50-87 intervals ±5-10pts, most deltas indistinguishable.
- Baseline arms: base at lower reasoning effort, cheaper model, prompt/harness tuning — adapter-at-high vs base-at-low is honest cost comparison.
- Bill composition: output tokens ≠ bill; context resend/input/cache reads dominate coding harnesses; tool-call reduction effect on input; self-host decode/KV overhead if LoRA served.
- Generalisability: harness/version lock-in, task-mix fit, OOD transfer, contamination/verifier quality, infra-failure handling in eval.
- Adoption gate: per (harness, effort, task-mix) cell, pre-registered ship threshold on cost/solved + success guardrail, canary with rollback.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Coding agents / evals
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: claim 40% fewer output tokens on commonly solved, accuracy -7pts at low effort. Proxy cost/solved ratio = 0.60 token ratio ÷ 0.91 accuracy ratio ≈ 0.66 before failure costs — still saving if failures cheap. But if failed attempts burn cap and 7% more tasks escalate to human hour, saving vanishes. Demand unconditional table by effort cell; adopt high-effort cell where accuracy held, reject low-effort cell.

The quantitative spine to state out loud is:

$$\text{cost per successful task}=\frac{\text{inference}+\text{tools}+\text{retries}+\text{eval}+\text{human review}}{\text{successful tasks}}$$

The denominator is verified successes, not requests: a cheaper request that fails more often, retries, or escalates to a human can raise true unit cost while every per-token chart improves. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Adopt globally on headline', 'when': 'Never without per-cell unconditional data.'}
- {'title': 'Prompt/effort tuning only', 'when': 'When adapter training/eval cost not amortised at your volume or harness churn high.'}

## Traps

- Commonly-solved subset presented as overall saving.
- Output tokens equated to bill.
- Intervals/n omitted.
- No lower-effort base control arm.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on commonly-solved conditioning, unconditional cost per solved, paired intervals. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Conditioning: tokens measured on all tasks or only commonly-solved subset? Tasks adapter newly loses are expensive retry/escalation cases excluded from efficiency numerator.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Unconditional metric: total cost per solved task = input+cache+output+tool+time+retries+human escalation ÷ tasks passed; failed attempts often burn step/token caps. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Generalisability: harness/version lock-in, task-mix fit, OOD transfer, contamination/verifier quality, infra-failure handling in eval.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Accuracy evidence: n tasks×attempts, avg@k vs pass@k/pass^k, paired per-task intervals — at n≈50-87 intervals ±5-10pts, most deltas indistinguishable. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Baseline arms: base at lower reasoning effort, cheaper model, prompt/harness tuning — adapter-at-high vs base-at-low is honest cost comparison.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around commonly-solved conditioning, unconditional cost per solved, paired intervals: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Ask for unconditional cost per solved task by effort cell, with paired intervals and failure/human costs — headline token saving is the start of diligence, not the conclusion.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Younes B. harness-adapter seed (practice-style; numbers author-reported) — https://lnkd.in/p/dq697_Ki

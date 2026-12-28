---
title: 'Solve rate drops 7 points, tokens per solved task drop 33%: ship the adapter?'
group: AI Product Manager
order: 241
---
# Solve rate drops 7 points, tokens per solved task drop 33%: ship the adapter?

> Category: Coding agents / ship decision · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A harness adapter drops coding solve rate 7 points but cuts tokens per solved task 33%. As AI PM, decide ship/no-ship by segment with break-even maths and guardrails.

## Angle

Break-even arithmetic, human escalation term, segment by task value. Strong answers separate the user outcome from the model behaviour, price the failure modes, and commit to a metric, a guardrail and a kill threshold before discussing roadmap. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Break-even: expected cost/success ≈ cost/attempt ÷ solve rate, plus failure/retry/human terms. Token ratio 0.67, accuracy ratio ~0.91 → proxy 0.74, ~26% saving before failure costs.
- Segment: routine/low-value tasks tolerate solve drop with retry; high-value/urgent tasks human escalation dominates — keep base/stronger effort there.
- Effort routing: adapter at effort where accuracy held, base/lower-effort controls compared; per-cell decision not global ship.
- Guardrails: solve rate by task class, escalation rate, time-to-resolution, developer acceptance/revert rate, cost/solved incl. human minutes.
- Experiment: paired task suite + canary cohort, pre-registered thresholds, rollback if escalation or revert rate breaches.
- Economics: adapter training/eval amortisation, harness lock-in/switching cost, serving overhead, volume needed to pay back.
- Comms: developers told where adapter applies, opt-out for critical repos, transparent quality/cost trade-off.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Coding agents / ship decision
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: 1,000 tasks/mo, base cost ₹800/task attempt, solve 81% → ₹988/success model cost. Adapter ₹536/attempt, solve 74% → ₹724/success. Extra 70 failures: if half retry successfully on base (+₹28k) and 35 escalate 1h at ₹2,000 (₹70k), added ₹98k/1,000 tasks = ₹98/task, erasing much saving on high-value mix but not routine mix where escalation is cheap retry. Ship routine segment, hold critical segment.

The quantitative spine to state out loud is:

$$\text{cost per successful task}=\frac{\text{inference}+\text{tools}+\text{retries}+\text{eval}+\text{human review}}{\text{successful tasks}}$$

The denominator is verified successes, not requests: a cheaper request that fails more often, retries, or escalates to a human can raise true unit cost while every per-token chart improves. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Ship everywhere with retry-on-failure', 'when': 'When retry is automatic/cheap and failure detection reliable (tests/verifier).'}
- {'title': 'Reject adapter entirely', 'when': 'When solve drop concentrated in valuable tasks or trust cost high.'}

## Traps

- Token saving without escalation term.
- Global ship ignoring effort/task cells.
- Developer trust/revert rate unmeasured.
- Training cost amortisation ignored.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on break-even arithmetic, human escalation term, segment by task value. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Break-even: expected cost/success ≈ cost/attempt ÷ solve rate, plus failure/retry/human terms. Token ratio 0.67, accuracy ratio ~0.91 → proxy 0.74, ~26% saving before failure costs.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Segment: routine/low-value tasks tolerate solve drop with retry; high-value/urgent tasks human escalation dominates — keep base/stronger effort there. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Economics: adapter training/eval amortisation, harness lock-in/switching cost, serving overhead, volume needed to pay back.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Effort routing: adapter at effort where accuracy held, base/lower-effort controls compared; per-cell decision not global ship. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Guardrails: solve rate by task class, escalation rate, time-to-resolution, developer acceptance/revert rate, cost/solved incl. human minutes.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around break-even arithmetic, human escalation term, segment by task value: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Ship by segment where break-even survives failure and human costs, hold where escalation dominates, and pre-commit rollback guardrails.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Younes B. seed; Bo Shen cost-per-solved framing (practice-style) — https://lnkd.in/p/dq697_Ki

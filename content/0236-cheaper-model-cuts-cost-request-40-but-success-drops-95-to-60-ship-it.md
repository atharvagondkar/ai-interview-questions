---
title: 'Cheaper model cuts cost/request 40% but success drops 95% to 60%: ship it?'
group: AI Product Manager
order: 236
---
# Cheaper model cuts cost/request 40% but success drops 95% to 60%: ship it?

> Category: LLM economics / launch decision · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A cheaper model cuts cost per request 40% but task success falls from 95% to 60%, with retries and human cleanup. As PM, show the maths and decide.

## Angle

Cost per successful task, failures stay in numerator. Strong answers separate the user outcome from the model behaviour, price the failure modes, and commit to a metric, a guardrail and a kill threshold before discussing roadmap. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Metric: cost per successful task = all spend (model, retries, tools, eval, human review/escalation) ÷ tasks succeeded; report beside success rate, escalation, latency — never alone.
- Maths: normalise old cost/request=1.00, success .95 → 1.05/success before human cost. New .60/request, success .60 → 1.00/success model-only — apparently cheaper, until retries/human cleanup/escalation added.
- Add failure cost: failed tasks retry (often stronger model), human review minutes, customer churn/complaint risk; segment by task value — high-value tasks keep frontier model.
- Cascade alternative: cheap first + verifier + escalate on failure; break-even escalation rate; confidently-wrong cheap model is key risk, verifier design matters.
- Eval: golden set by segment, success definition, human-labelled; online A/B with quality guardrails and rollback trigger.
- Pricing/margin: cost/success by customer/feature, power-user burn, gross margin; cheaper model may enable lower price/new segment if quality bar segment-specific.
- Decision: ship only to segments where cost/success incl. human cost improves and quality guardrail holds; otherwise cascade or reject.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: LLM economics / launch decision
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: 1,000 tasks. Old: ₹100/request, 950 success → ₹105/success. New: ₹60/request, 600 success, 400 failures: 250 retry on old model (₹25,000) + 150 human cleanup 10min at ₹600/h (₹15,000). Total ₹60k+₹25k+₹15k=₹100k for ~880 eventual successes = ₹114/success plus worse latency/trust. Reject blanket ship; cascade cheap+verifier escalating 25% costs ₹60+0.25×₹100=₹85/task at 93% success = ₹91/success — ship cascade.

The quantitative spine to state out loud is:

$$\text{cost per successful task}=\frac{\text{inference}+\text{tools}+\text{retries}+\text{eval}+\text{human review}}{\text{successful tasks}}$$

The denominator is verified successes, not requests: a cheaper request that fails more often, retries, or escalates to a human can raise true unit cost while every per-token chart improves. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Ship cheap model to low-stakes segment', 'when': 'Drafts/summaries where failure cost near zero and users can regenerate.'}
- {'title': 'Negotiate/batch/cache instead', 'when': 'Quality unchanged; often larger safe saving than model downgrade.'}

## Traps

- Cost per request/token as headline.
- Failures excluded from numerator.
- Average hiding high-value segment regression.
- No verifier in cascade — confidently wrong passes.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on cost per successful task, failures stay in numerator. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Metric: cost per successful task = all spend (model, retries, tools, eval, human review/escalation) ÷ tasks succeeded; report beside success rate, escalation, latency — never alone.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Maths: normalise old cost/request=1.00, success .95 → 1.05/success before human cost. New .60/request, success .60 → 1.00/success model-only — apparently cheaper, until retries/human cleanup/escalation added. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Pricing/margin: cost/success by customer/feature, power-user burn, gross margin; cheaper model may enable lower price/new segment if quality bar segment-specific.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Add failure cost: failed tasks retry (often stronger model), human review minutes, customer churn/complaint risk; segment by task value — high-value tasks keep frontier model. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Cascade alternative: cheap first + verifier + escalate on failure; break-even escalation rate; confidently-wrong cheap model is key risk, verifier design matters.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around cost per successful task, failures stay in numerator: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Divide by successes, add retry and human costs, segment by value — the cheaper request is often the more expensive outcome.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Ashish Sahu cost seed; Akrta cost-per-successful-task framing via llm-cost sweep (practice-style) — https://lnkd.in/p/dGgTHU5K

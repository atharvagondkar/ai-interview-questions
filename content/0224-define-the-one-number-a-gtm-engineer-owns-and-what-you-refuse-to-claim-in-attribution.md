---
title: 'Define the one number a GTM Engineer owns — and what you refuse to claim in attribution'
group: Product Manager
order: 224
---
# Define the one number a GTM Engineer owns — and what you refuse to claim in attribution

> Category: GTM metrics / attribution · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A CRO asks what single number the GTM Engineer owns: qualified meetings, minutes-to-first-contact, or % pipeline traceable to source. Choose, defend with guardrails, and design attribution you can honestly report.

## Angle

Outcome ownership with guardrails; attribution honesty. Strong answers define the owned number precisely, refuse attribution they cannot trace, and show the trade-off against the next-best use of the same team and budget. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Candidates: qualified meetings (outcome, lagging, shared with sales), speed-to-lead (controllable, proxy), traceable pipeline % (data quality, gameable). Pick primary by controllability×business value.
- Recommendation structure: own qualified meetings from system-sourced/routed leads with guardrails speed-to-lead p95, misroute rate, cost/meeting, rep acceptance — prevents gaming volume with junk.
- Definitions before dashboards: MQL/SQL/qualified agreed with Sales+RevOps, frozen per quarter, change-logged; definition wars resolved by named approver.
- Attribution: multi-touch touches recorded (signal, ad, sequence, event) with timestamps; report influenced vs sourced separately; refuse single-touch causal claims without experiment/holdout.
- Incrementality where feasible: holdout segments, geo/account splits, pre/post with seasonality caveats; label modelled vs measured.
- Reporting cadence: weekly operational (SLA, routing, fill, cost/record), monthly outcome (meetings, pipeline, conversion by signal/route), quarterly definition/threshold review.
- Failure modes: reps cherry-pick, thresholds drift, signal decay, CRM hygiene collapse — each with owner and alert.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: GTM metrics / attribution
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: meeting touched by job-change signal (day 0), ad click (day 3), outbound sequence (day 5), booked day 7. Report: sourced by outbound sequence, influenced by signal+ad, signal freshness 7 days at booking. Claiming 'signal generated ₹40L pipeline' from last-touch alone is refused; holdout accounts without signal routing show meeting-rate lift 1.8%→2.6%, that increment is the claimable number.

The quantitative spine to state out loud is:

$$\text{cost per verified record}=\frac{\sum\text{provider credits}+\text{verification cost}}{\text{records verified correct}}$$

Fill rate alone rewards confident garbage: the unit that matters is a record verified correct and deduplicated, priced against the pipeline it actually creates. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Speed-to-lead as primary', 'when': 'Early-stage team fixing response time; switch to meetings once SLA is reliably met.'}
- {'title': 'Traceable pipeline % as primary', 'when': 'Data-foundation phase where CRM truth itself is the deliverable.'}

## Traps

- Owning a number sales controls entirely with no guardrails.
- Last-touch attribution presented as causality.
- Definitions changing mid-quarter to hit target.
- Cost per meeting ignored while volume is chased.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on outcome ownership with guardrails; attribution honesty. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Candidates: qualified meetings (outcome, lagging, shared with sales), speed-to-lead (controllable, proxy), traceable pipeline % (data quality, gameable). Pick primary by controllability×business value.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Recommendation structure: own qualified meetings from system-sourced/routed leads with guardrails speed-to-lead p95, misroute rate, cost/meeting, rep acceptance — prevents gaming volume with junk. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Reporting cadence: weekly operational (SLA, routing, fill, cost/record), monthly outcome (meetings, pipeline, conversion by signal/route), quarterly definition/threshold review.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Definitions before dashboards: MQL/SQL/qualified agreed with Sales+RevOps, frozen per quarter, change-logged; definition wars resolved by named approver. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Attribution: multi-touch touches recorded (signal, ad, sequence, event) with timestamps; report influenced vs sourced separately; refuse single-touch causal claims without experiment/holdout.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around outcome ownership with guardrails; attribution honesty: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Own the outcome closest to revenue you can actually move, guard it against gaming, and report attribution as sourced/influenced/incremental — never as invented causality.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Muskan Jain seed; GTM JD corroboration in dossier (practice-style) — https://lnkd.in/p/deqm4zDj

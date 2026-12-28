---
title: 'RevOps lead and VP Sales disagree on MQL definition mid-deployment: what do you ship?'
group: Forward Deployed PM
order: 225
---
# RevOps lead and VP Sales disagree on MQL definition mid-deployment: what do you ship?

> Category: GTM deployment / discovery · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You are deploying scoring/routing for a Series B SaaS. RevOps and VP Sales disagree on MQL definition, reps distrust routed leads, pilot deadline is 6 weeks. Run discovery, scope a paid pilot with approver and success metric, and sequence the build.

## Angle

Definition conflict, trust repair, measurable pilot scope. Strong answers scope a wedge that ships inside the customer's constraints, name the stakeholder decision that unblocks it, and convert deployment learning into product evidence. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Discovery: 'show me last time it broke' with each stakeholder; quantify cost of current state (speed-to-lead, misroutes, duplicate accounts, rep time) from CRM data, not opinions.
- Separate definition decision from build: named approver (CRO/VP Sales), decision date, interim definition frozen for pilot with change log; scoring thresholds configurable, not hard-coded.
- Trust diagnosis: sample rejected leads with reps — data wrong, score wrong, routing wrong, message wrong, or incentives? Fix dominant cause first, publish rejection-reason dashboard.
- Pilot scope: one segment/region, dedupe→enrich→score→route slice, human approval on routing initially, success metric agreed (e.g. p95 speed-to-lead <5min, rep acceptance ≥80%, meeting rate vs control).
- Sequence 90 days: audit/dedupe → enrichment/scoring → routing/SLA → agent assists; defer AI SDR copy until routing trust proven.
- Commercial: paid pilot with approver, success criteria, expansion trigger, data-access/security review path; free POC expiry terms explicit.
- Comms: weekly scorecard to both stakeholders with same numbers; escalate definition deadlock with cost-of-delay quantified.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: GTM deployment / discovery
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: audit shows 38% duplicate accounts, median speed-to-lead 11h, reps reject 45% routed leads mostly for wrong territory (routing) not score. Pilot freezes interim MQL (fit≥60 + intent signal <14d), fixes territory rules first, human-approves routes 2 weeks. Acceptance 55%→84%, speed-to-lead p95 4.2min; definition decision made with pilot data instead of opinion war.

The quantitative spine to state out loud is:

$$\text{effective authority}=\text{grant}\cap\text{scope}\cap\text{validity window}\cap\text{not-revoked}$$

Authority is an intersection, re-evaluated at use time: a grant that has expired, exceeded scope, or been revoked authorises nothing, however convincing the original approval looked. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Ship full automation immediately', 'when': 'Only where definitions/trust already strong and data clean.'}
- {'title': 'Pause until definitions perfect', 'when': 'When regulatory/compliance definition is at stake; otherwise pilot with frozen interim definition.'}

## Traps

- Building scoring before dedupe/territory truth.
- Letting both stakeholders keep private definitions.
- AI copy generation while routing trust is broken.
- Free pilot with no approver or success metric.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on definition conflict, trust repair, measurable pilot scope. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Discovery: 'show me last time it broke' with each stakeholder; quantify cost of current state (speed-to-lead, misroutes, duplicate accounts, rep time) from CRM data, not opinions.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Separate definition decision from build: named approver (CRO/VP Sales), decision date, interim definition frozen for pilot with change log; scoring thresholds configurable, not hard-coded. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Commercial: paid pilot with approver, success criteria, expansion trigger, data-access/security review path; free POC expiry terms explicit.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Trust diagnosis: sample rejected leads with reps — data wrong, score wrong, routing wrong, message wrong, or incentives? Fix dominant cause first, publish rejection-reason dashboard. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Pilot scope: one segment/region, dedupe→enrich→score→route slice, human approval on routing initially, success metric agreed (e.g. p95 speed-to-lead <5min, rep acceptance ≥80%, meeting rate vs control).

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around definition conflict, trust repair, measurable pilot scope: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Freeze an interim definition with a named approver, fix the dominant trust breaker first, and let a measured pilot settle the argument.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Sanskriti Arora — FDE discovery post; Muskan Jain seed (practice-style) — https://www.linkedin.com/posts/sanskriti-arora-452454293_i-talk-with-brilliant-ai-founders-who-are-activity-7532918110941786112-BIo4

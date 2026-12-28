---
title: 'Qualified lead to right rep in under 5 minutes: design routing that survives timeouts'
group: Forward Deployed Engineering
order: 222
---
# Qualified lead to right rep in under 5 minutes: design routing that survives timeouts

> Category: GTM systems / routing · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design inbound lead routing: form fill to correct rep in <5 minutes, with enrichment, fit/intent scoring, territory/capacity rules and SLA timers. What happens when enrichment, CRM or scoring times out?

## Angle

Speed-to-lead with graceful degradation, never lose the lead. Strong answers design for the customer's real systems: permission boundaries, failure injection, verification after write, and a rollback the customer's operators can actually run. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Capture first, enrich async: persist raw lead + idempotency key immediately, acknowledge fast; enrichment/scoring/routing as pipeline stages with per-stage timeouts and retries.
- Data model: Account/Contact/Lead dedupe on domain+email, survivorship rules, one record per company invariant under concurrent writes.
- Scoring separate fit vs intent; thresholds route AE (hot) / SDR / nurture; signal freshness decays score; SKIP/abstain path for bad fit.
- Routing rules: territory, segment, capacity, round-robin fairness, existing owner/account team precedence; SLA timer starts at capture, escalation at breach risk.
- Timeout policy per dependency: enrichment timeout → route on form data with provisional score, backfill later; CRM write failure → queue + retry + alert, lead visible in ops queue; scoring down → rules fallback.
- Write safety: verification-after-write (re-read CRM record), change log, reversible assignments, human override with reason codes feeding threshold tuning.
- Metrics: p50/p95 speed-to-lead, % routed <5min, misroute rate, rep acceptance, meeting rate by route, enrichment cost/verified record, SLA breaches by cause.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: GTM systems / routing
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: budget p95 5min = capture 5s + dedupe 10s + enrichment waterfall capped 90s (stop first verified) + scoring 5s + CRM write/verify 20s + notification 10s ≈ 2.3min, leaving retry headroom. Enrichment provider hangs → 90s cap fires, lead routes provisionally to SDR queue at 2min instead of dying in a spinner; backfill updates score and can re-route before first touch.

The quantitative spine to state out loud is:

$$\text{cost per verified record}=\frac{\sum\text{provider credits}+\text{verification cost}}{\text{records verified correct}}$$

Fill rate alone rewards confident garbage: the unit that matters is a record verified correct and deduplicated, priced against the pipeline it actually creates. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Batch routing every hour', 'when': 'Low volume / non-time-sensitive segments; loses speed-to-lead advantage where intent decays in minutes.'}
- {'title': 'Human triage queue', 'when': 'Enterprise named accounts where misroute cost exceeds delay cost.'}

## Traps

- Enrichment on critical path with no timeout — one vendor hangs all leads.
- Fit and intent blended into one opaque score.
- Routing before dedupe — duplicates to two reps.
- No provisional route: perfect data or lost lead.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on speed-to-lead with graceful degradation, never lose the lead. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Capture first, enrich async: persist raw lead + idempotency key immediately, acknowledge fast; enrichment/scoring/routing as pipeline stages with per-stage timeouts and retries.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Data model: Account/Contact/Lead dedupe on domain+email, survivorship rules, one record per company invariant under concurrent writes. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Write safety: verification-after-write (re-read CRM record), change log, reversible assignments, human override with reason codes feeding threshold tuning.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Scoring separate fit vs intent; thresholds route AE (hot) / SDR / nurture; signal freshness decays score; SKIP/abstain path for bad fit. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Routing rules: territory, segment, capacity, round-robin fairness, existing owner/account team precedence; SLA timer starts at capture, escalation at breach risk.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around speed-to-lead with graceful degradation, never lose the lead: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Persist first, enrich with caps, route provisionally on timeout, verify every CRM write — speed-to-lead is a reliability design, not a Clay workflow screenshot.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Muskan Jain — GTM Engineer JD seed; Fahad Ali Khan lead-engine post (practice-style) — https://lnkd.in/p/deqm4zDj

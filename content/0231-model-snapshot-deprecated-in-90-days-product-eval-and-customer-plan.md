---
title: 'Model snapshot deprecated in 90 days: product, eval and customer plan'
group: Product Manager
order: 231
---
# Model snapshot deprecated in 90 days: product, eval and customer plan

> Category: Model lifecycle / platform PM · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your top enterprise use case runs on a model snapshot the vendor will deprecate in 90 days. As PM, walk through migration, eval gates, customer communication and rollback/contingency.

## Angle

Prompt+model+tools+retrieval as one versioned deployable unit. Strong answers define the owned number precisely, refuse attribution they cannot trace, and show the trade-off against the next-best use of the same team and budget. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Inventory: which customers/workflows/prompts/tools depend on snapshot, traffic, contractual commitments, data-residency constraints on replacements.
- Candidate evaluation: golden sets per use case/customer slice, quality/latency/cost/safety scorecard, prompt/tool adjustments versioned with model as one release unit; no silent swap.
- Migration plan: shadow traffic → canary by tenant/cohort → staged rollout with per-slice bars, rollback to snapshot while available, contingency if replacement regresses (alternate vendor/self-hosted, feature degradation).
- Customer comms: early notice with timeline, what changes/doesn't, eval evidence shared, opt-in windows for regulated accounts, support/runbook readiness.
- Commercial: price/cost delta, margin impact, contract clauses on model changes, negotiation leverage (commitment vs flexibility).
- Registry/lifecycle fix: agent registry owner/version/capabilities, deprecation calendar alerts, eval gates in CI for model/prompt/tool changes, retirement checklist.
- Metrics: quality by slice, cost/task, latency, incident/complaint rate during migration; decision log with approver.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Model lifecycle / platform PM
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: replacement model +4pts general quality but -6pts on legal-clause slice and 18% higher cost/task. Plan: prompt/tool retune recovers legal slice to -1pt, canary 5% tenants 2 weeks, regulated accounts migrate last with customer-specific eval report. Comms at day 0/30/60/85 with evidence; rollback trigger pre-committed if complaint rate doubles.

The quantitative spine to state out loud is:

$$\text{effective authority}=\text{grant}\cap\text{scope}\cap\text{validity window}\cap\text{not-revoked}$$

Authority is an intersection, re-evaluated at use time: a grant that has expired, exceeded scope, or been revoked authorises nothing, however convincing the original approval looked. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Silent swap to newest model', 'when': 'Only low-stakes consumer features with strong online guardrails.'}
- {'title': 'Pin/self-host old snapshot', 'when': 'When licence/weights allow and regression risk outweighs serving cost.'}

## Traps

- Treating model swap as config change with no eval.
- Average quality hiding slice regression.
- Customer notice after migration.
- No registry — discovering dependencies during incident.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on prompt+model+tools+retrieval as one versioned deployable unit. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Inventory: which customers/workflows/prompts/tools depend on snapshot, traffic, contractual commitments, data-residency constraints on replacements.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Candidate evaluation: golden sets per use case/customer slice, quality/latency/cost/safety scorecard, prompt/tool adjustments versioned with model as one release unit; no silent swap. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Registry/lifecycle fix: agent registry owner/version/capabilities, deprecation calendar alerts, eval gates in CI for model/prompt/tool changes, retirement checklist.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Migration plan: shadow traffic → canary by tenant/cohort → staged rollout with per-slice bars, rollback to snapshot while available, contingency if replacement regresses (alternate vendor/self-hosted, feature degradation). Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Customer comms: early notice with timeline, what changes/doesn't, eval evidence shared, opt-in windows for regulated accounts, support/runbook readiness.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around prompt+model+tools+retrieval as one versioned deployable unit: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Version model+prompt+tools as one unit, gate migration on per-slice evals, communicate early with evidence, and fix the registry so the next deprecation is a calendar event, not a crisis.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Kehinde Ogunlowo lifecycle plane; Priya Sarkar enterprise stack (practice-style) — https://www.linkedin.com/posts/kehinde-ogunlowo_agenticai-aiarchitecture-llmops-activity-7501647948691189760-PaWb

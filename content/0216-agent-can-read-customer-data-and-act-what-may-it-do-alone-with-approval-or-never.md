---
title: 'Agent can read customer data and act: what may it do alone, with approval, or never?'
group: AI Product Manager
order: 216
---
# Agent can read customer data and act: what may it do alone, with approval, or never?

> Category: Agents / permissions · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A customer-success agent connected via MCP can read account and renewal-risk data, draft outreach, modify CRM records, open confidential contracts and trigger workflows. As PM, define autonomy tiers, approval UX and trust metrics.

## Angle

Permission design as product design; graduated autonomy with evidence. Strong answers separate the user outcome from the model behaviour, price the failure modes, and commit to a metric, a guardrail and a kill threshold before discussing roadmap. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Tier by reversibility×blast radius×data sensitivity: autonomous = read/draft/summarise within user's own permissions; approval = CRM writes, customer-facing sends, workflow triggers; never autonomous = confidential contract access beyond role, pricing/commitment changes, deletions, payments.
- Permission inherits user identity, never agent superuser; read vs write tools separate; discovery shows only policy-allowed tools.
- Approval UX shows exact diff, evidence, affected records, undo path; approve/edit/reject in one surface; batch low-risk, never batch consequential.
- Graduated autonomy: gates relax per action class only with evidence — accuracy, edit-before-approve rate, override rate, incident rate over meaningful volume; auto-tighten on incident.
- Trust metrics beyond completion: approval rate, edit rate, stale-approval expiry, time-to-review, post-action reversal, audit completeness, customer complaints.
- Auditability as adoption feature: who/what/when/evidence per action, exportable for enterprise review; kill switch per tool/tenant.
- Launch: shadow/draft-only → approval for writes → narrow autonomous classes; pre-committed rollback triggers.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Agents / permissions
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: agent flags renewal risk and drafts email autonomously (read+draft). Updating CRM stage needs approval showing old→new value. Opening a confidential contract the CSM cannot access is never-tier — tool not even discoverable for that credential. After 500 approved stage updates with 98% unedited and zero incidents, that one class graduates to autonomous with sampling audit; sends stay gated.

The quantitative spine to state out loud is:

$$\text{effective authority}=\text{grant}\cap\text{scope}\cap\text{validity window}\cap\text{not-revoked}$$

Authority is an intersection, re-evaluated at use time: a grant that has expired, exceeded scope, or been revoked authorises nothing, however convincing the original approval looked. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Full autonomy with post-hoc audit', 'when': 'Only for reversible, low-value, high-volume actions with proven accuracy and instant undo.'}
- {'title': 'Approve everything forever', 'when': 'Right at launch/regulated accounts; becomes rubber-stamping if volume grows without tiering.'}

## Traps

- Measuring task completion while trust collapses (edit/reversal rates ignored).
- Agent credential broader than the human it serves.
- Approval screen without exact diff/evidence — rubber stamp by design.
- Relaxing gates by calendar instead of evidence per action class.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on permission design as product design; graduated autonomy with evidence. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Tier by reversibility×blast radius×data sensitivity: autonomous = read/draft/summarise within user's own permissions; approval = CRM writes, customer-facing sends, workflow triggers; never autonomous = confidential contract access beyond role, pricing/commitment changes, deletions, payments.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Permission inherits user identity, never agent superuser; read vs write tools separate; discovery shows only policy-allowed tools. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Auditability as adoption feature: who/what/when/evidence per action, exportable for enterprise review; kill switch per tool/tenant.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Approval UX shows exact diff, evidence, affected records, undo path; approve/edit/reject in one surface; batch low-risk, never batch consequential. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Graduated autonomy: gates relax per action class only with evidence — accuracy, edit-before-approve rate, override rate, incident rate over meaningful volume; auto-tighten on incident.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around permission design as product design; graduated autonomy with evidence: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

My principle: autonomy is earned per action class with evidence, approval shows the exact change, and some actions stay never-autonomous regardless of model quality.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Ameet Patra — MCP-era PM permission post (practice-style discussion prompt) — https://www.linkedin.com/posts/ameet-patra_in-the-mcp-era-product-managers-need-to-activity-7524747075767390208-ezBR

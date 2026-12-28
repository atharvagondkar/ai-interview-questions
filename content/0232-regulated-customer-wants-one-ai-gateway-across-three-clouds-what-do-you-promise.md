---
title: 'Regulated customer wants one AI gateway across three clouds: what do you promise?'
group: Forward Deployed PM
order: 232
---
# Regulated customer wants one AI gateway across three clouds: what do you promise?

> Category: Enterprise deployment / gateway · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A regulated customer wants one AI gateway across AWS/GCP/Azure. As FDPM, define promises on residency, audit, cost attribution and availability — and what you explicitly do not promise.

## Angle

Promise discipline: compliance-first routing, audit, chargeback, honest non-promises. Strong answers scope a wedge that ships inside the customer's constraints, name the stakeholder decision that unblocks it, and convert deployment learning into product evidence. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Discovery: data classifications, residency jurisdictions, regulator/audit requirements, existing cloud commitments, identity provider, apps/use cases in scope vs out.
- Promise: policy-filtered routing (residency/security before cost), per-app virtual keys/budgets, audit log of routing decisions (model, region, policy version, cost) without storing sensitive prompts by default.
- Promise: cost attribution by team/app/model reconciled to provider invoices within tolerance, budget alerts/fail-closed caps, compliant fallback only.
- Do not promise: identical model behaviour across clouds, zero latency overhead, exact pre-execution cost (output tokens unknown), provider price stability, audit of provider internals.
- Pilot: one region + two use cases, golden evals, security review, load/latency test, 30/60/90 rollout with golden-path templates for app teams.
- Adoption: platform team not bottleneck — self-service onboarding, playground, templates; adoption metrics and support model.
- Commercial: platform fee vs pass-through inference, margin transparency, exit/portability of policies/logs.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Enterprise deployment / gateway
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: customer demands 'always cheapest model globally'. Response: cheapest among compliant eligible set per data class; EU personal data never leaves EU even if US model 40% cheaper — quantified trade-off signed by compliance. Audit promise: every request traceable to policy version + model + region; non-promise: exact cost before generation, instead reservation + post-hoc reconciliation within 2% monthly.

The quantitative spine to state out loud is:

$$\text{cost per successful task}=\frac{\text{inference}+\text{tools}+\text{retries}+\text{eval}+\text{human review}}{\text{successful tasks}}$$

The denominator is verified successes, not requests: a cheaper request that fails more often, retries, or escalates to a human can raise true unit cost while every per-token chart improves. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Per-cloud separate gateways', 'when': 'When residency/sovereignty or org politics outweigh unified policy benefits.'}
- {'title': 'Buy vendor gateway', 'when': 'Faster compliance features; evaluate key custody, log ownership, lock-in.'}

## Traps

- Promising exact pre-execution cost.
- Cheapest-global routing violating residency.
- Audit log storing full sensitive prompts.
- Platform as ticket queue bottleneck.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on promise discipline: compliance-first routing, audit, chargeback, honest non-promises. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Discovery: data classifications, residency jurisdictions, regulator/audit requirements, existing cloud commitments, identity provider, apps/use cases in scope vs out.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Promise: policy-filtered routing (residency/security before cost), per-app virtual keys/budgets, audit log of routing decisions (model, region, policy version, cost) without storing sensitive prompts by default. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Adoption: platform team not bottleneck — self-service onboarding, playground, templates; adoption metrics and support model.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Promise: cost attribution by team/app/model reconciled to provider invoices within tolerance, budget alerts/fail-closed caps, compliant fallback only. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Do not promise: identical model behaviour across clouds, zero latency overhead, exact pre-execution cost (output tokens unknown), provider price stability, audit of provider internals.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around promise discipline: compliance-first routing, audit, chargeback, honest non-promises: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Promise compliance-first routing, auditable decisions and reconciled attribution — and put the non-promises in writing before signature.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Suresh Rajashekaraiah — AI gateway post; Ash Salem operating model (practice-style) — https://www.linkedin.com/posts/suresh-rajashekaraiah_enterprisearchitecture-aigateway-agenticai-activity-7529740199459762176-h7_h

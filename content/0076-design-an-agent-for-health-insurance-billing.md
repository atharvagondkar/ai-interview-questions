---
title: Design an agent for health-insurance billing
group: Forward Deployed PM
order: 76
---
# Design an agent for health-insurance billing

> Category: Deployment case · Difficulty: very hard · Company: Sierra (reported question) · Status: single report · Sourcename: ProductInterview — Sierra Agent PM loop

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design an AI agent helping members with billing, payments and financial-assistance eligibility. Scope, guardrails, success metrics.

## Solution

### Points

- Scope wedge: explain bill, check payment status, eligibility pre-screen — not adjudicating claims or giving financial advice.
- Guardrails: identity verification before account data, exact-figure grounding from billing system (no generated numbers), audit trail.
- Escalation: distress, disputes, vulnerability signals → human with full context; language/accessibility coverage.
- Metrics: resolution without repeat contact, payment completion, complaint rate, QA-graded empathy+accuracy samples.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is regulated money conversations: accuracy, empathy, escalation.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Member --> identity verification --> billing agent (scoped)
                                          |
              +---------------------------+------------------+
              v                           v                  v
        Explain bill              Payment status    Eligibility
        (exact figures            (from billing     pre-screen
         from billing system)      system)          only
              +---------------------------+------------------+
                                          |
                    Distress/dispute/vulnerability?
                              yes |          | no
                                  v          v
                         Human + full     Resolve; audit trail
                         context          no generated numbers
Metrics: resolution w/o repeat contact | payment completion
```

## Deep dive — derivations, edge cases and decision rules

A billing agent's core risk is asymmetric: a fluent but wrong number costs far more than a slow correct one, because members act on it — they pay, delay care, or miss an assistance deadline. So the architecture separates language from arithmetic: the model may explain, summarise, and ask, but every figure must be copied from a tool call into the billing system of record, with the source field logged. Formally, treat each turn as choosing an action $a$ from {explain, fetch, escalate, refuse} to minimise expected loss $\mathbb{E}[L] = \sum_s P(s\mid x)\,L(a,s)$ over member states $s$ including distress, dispute, and vulnerability; when the posterior on a high-loss state crosses a threshold, escalation dominates any resolution attempt. Identity verification is a hard gate, not a confidence score: no account-specific data before authentication, and minimum-necessary disclosure thereafter, because a billing balance plus a procedure name is protected health information in effect even when it looks like mere finance.

$$\mathbb{E}[L(a)] = \sum_s P(s\mid x)\,L(a,s), \qquad \text{escalate if } P(\text{distress or dispute}\mid x) > \tau$$

Eligibility pre-screening needs the same discipline: the agent can collect income and household inputs and indicate likely programmes, but the determination belongs to the plan's rules engine or a human, and the wording must preserve that distinction — "you may qualify, here is how to apply" rather than a promise. Payment actions require explicit confirmation of amount, method, and date, read back verbatim, because a misheard digit in voice creates a real financial transaction.

**Hypothetical worked example (illustrative only).** Suppose the agent handles 60,000 billing contacts a month, a human contact costs a hypothetical ₹650 fully loaded, and the agent costs ₹90 per contact including model, telephony, and QA sampling. If it fully resolves a fraction $r$ without repeat contact within 14 days, monthly saving is $60{,}000\,(r \times 650 - 90)$ after accounting for escalated contacts still needing humans — more precisely, break-even needs $r \times 650 = 90 + (1-r)\times 0$ in the simplest framing, giving $r^* \approx 14\%$. But add harm: if 0.3% of agent contacts state a wrong figure and each generates a complaint, rework, and goodwill cost of ₹8,000, expected harm is $60{,}000 \times 0.003 \times 8{,}000 = $ ₹14.4 lakh a month, wiping out savings at $r=30\%$ ($60{,}000 \times (195-90)=$ ₹63 lakh gross, so still positive, but at $r=18\%$ gross saving is ₹16.2 lakh and harm nearly cancels it). Sensitivity: cutting wrong-figure rate to 0.05% via tool-grounded numbers reduces harm to ₹2.4 lakh, which is worth more than raising resolution by several points — accuracy investment dominates containment investment.

Edge cases: a member disputes a charge that may fall under surprise-billing protections — the agent must not adjudicate, but should recognise the pattern, avoid demanding payment, and route to the disputes team with the timeline captured. A caller is a spouse or adult child, not the member — personal-representative rules govern what can be disclosed, so verify authority before discussing specifics. A member signals inability to pay for medication — that is a vulnerability and possibly clinical-risk signal; offer assistance screening and a human, never a payment-plan sales pitch. Non-English speakers and low-literacy members need language coverage and plain-language summaries, measured as separate quality slices.

Decision rules: if figure-grounding cannot be guaranteed for a data source, then that intent stays human-only until the API exists. If QA-graded accuracy on any language slice falls below 98% for stated figures, then pause that slice, not just retrain. If repeat-contact rate within 14 days exceeds the human baseline, then containment is fake and the intent returns to design. If distress-classifier precision is low, then bias $\tau$ toward escalation anyway; a needless handoff costs minutes, a missed crisis costs trust and possibly safety.

### Sources
- [HHS — HIPAA minimum necessary standard](https://www.hhs.gov/hipaa/for-professionals/faq/minimum-necessary/index.html)
- [CMS — The No Surprises Act at a Glance](https://www.cms.gov/files/document/nsa-at-a-glance.pdf)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

regulated money conversations: accuracy, empathy, escalation

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Escalation: distress, disputes, vulnerability signals → human with full context; language/accessibility coverage. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around regulated money conversations: accuracy, empathy, escalation: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Scope wedge: explain bill, check payment status, eligibility pre-screen — not adjudicating claims or giving financial advice. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to regulated money conversations: accuracy, empathy, escalation; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Guardrails: identity verification before account data, exact-figure grounding from billing system (no generated numbers), audit trail. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove regulated money conversations: accuracy, empathy, escalation and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Design an agent for health-insurance billing”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is regulated money conversations: accuracy, empathy, escalation. I would start by scope wedge: explain bill, check payment status, eligibility pre-screen — not adjudicating claims or giving financial advice. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

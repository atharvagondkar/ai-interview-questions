---
title: Buyer–user gap
group: Forward Deployed PM
order: 75
---
# Buyer–user gap

> Category: Discovery · Difficulty: hard · Company: Harvey (loop pattern) · Status: single report · Sourcename: ProductInterview — Harvey AI PM loop

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

The partner who bought your AI tool never uses it; associates who use it daily weren't consulted. How do you run discovery and success metrics?

## Solution

### Points

- Parallel discovery tracks: buyer (risk, cost, competitive pressure) vs operator (workflow, time, quality bar) — never conflate.
- Success metric = workflow completion rate by practice/team, not seats activated or sponsor satisfaction alone.
- Design for operator trust: citations, control, speed; report buyer outcomes derived from operator usage.
- Rejection signal to avoid: demoing to buyer features operators hate (extra steps, surveillance feel).

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is buyer metrics ≠ operator workflow completion.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Buyer (partner)                    Operators (associates)
risk | cost | competition          workflow | time | quality bar
        |                                   |
        v                                   v
Buyer discovery track              Operator discovery track
        |                                   |
        +---------------+-------------------+
                        v
Design for operator trust: citations, control, speed
                        |
                        v
Metric: workflow completion rate by practice/team
        (not seats activated, not sponsor satisfaction alone)
                        |
                        v
Report buyer outcomes derived from operator usage
```

## Deep dive — derivations, edge cases and decision rules

The buyer–user gap is a principal–agent problem with two principals. The partner buys risk reduction and leverage — more matters handled per associate, defensible quality, a story for clients — while the associate optimises for not being embarrassed in front of a supervising partner, finishing by midnight, and not re-checking a machine's citations. Adoption is therefore multiplicative, not additive: realised value $V = S \times A \times Q \times T$, where $S$ is seats deployed, $A$ is the fraction of eligible tasks associates actually route through the tool, $Q$ is quality per completed task, and $T$ is time saved per task. A demo that raises perceived $Q$ for the buyer while lowering $A$ — because it adds a review step, exposes associate usage to partners, or slows the first draft — can reduce $V$ even as the sales meeting goes brilliantly. This is why discovery must measure the associate's current workflow cost directly: where do they start, what do they paste where, what do they distrust, and what would make them delete the tab.

$$V = S \cdot A \cdot Q \cdot T, \qquad \frac{\partial V}{V} = \frac{\partial A}{A} + \frac{\partial Q}{Q} + \frac{\partial T}{T}$$

The elasticity form shows a 20% adoption loss exactly cancels a 20% quality gain, which reframes roadmap arguments: citation hover-previews that raise associate trust may beat a smarter model, because they move $A$. It also dictates metric design — report workflow completion rate per practice group (eligible tasks finished in-tool without falling back to the old method) as the leading indicator, and derive buyer metrics such as realised hours from that, never from logins.

**Hypothetical worked example (illustrative only).** Suppose a firm buys 300 seats at a hypothetical ₹18,000 per seat per month, so ₹54 lakh monthly. Associates each handle 40 eligible research tasks a month; the tool saves 35 minutes per completed task, and associate time is valued at ₹4,000 an hour, so each completion is worth about ₹2,333. Break-even completions per month are $5{,}400{,}000 / 2{,}333 \approx 2{,}315$, out of $300 \times 40 = 12{,}000$ eligible tasks — an adoption-completion rate of only about $19\%$. That sounds easy until discovery reveals associates route just 8% of tasks through it because outputs need heavy citation checking, yielding 960 completions worth ₹22.4 lakh against ₹54 lakh cost: the renewal dies despite delighted partners. Sensitivity: if citation verification time halves and completion rises to 22%, value reaches ₹61.6 lakh and the account clears break-even; if seat price were ₹12,000 instead, break-even adoption falls to about $13\%$, changing which product investments are worth funding.

Edge cases: associates are billed by the hour, so time saved reduces firm revenue unless partners reprice — surface this incentive conflict early and frame value as capacity for more matters, not fewer hours. The buyer wants usage surveillance dashboards — negotiate aggregate, practice-level reporting, because individual monitoring measurably suppresses $A$. A practice group with genuinely different quality bars (tax versus litigation) needs separate golden sets and thresholds, not one firm-wide average. Junior associates love it, seniors block it — recruit a respected senior as quality arbiter for the eval set so rejection is about standards, not status.

Decision rules: if weekly active associates are below 40% of seats after six weeks, then stop selling expansion and fund workflow integration instead. If completion rate differs by more than 15 points between practice groups, then treat it as a fit problem in the low group, not a training problem. If buyer requests a feature associates rated as friction in discovery, then require a pilot A/B on completion rate before shipping. If realised value per seat is below licence cost for two consecutive months, then raise it with the partner yourself with a remediation plan.

### Sources
- [ISO 9241-210 — Human-centred design for interactive systems](https://www.iso.org/standard/9241-210)
- [Nielsen Norman Group — Stakeholder Analysis for UX Projects](https://www.nngroup.com/articles/stakeholder-analysis/)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

buyer metrics ≠ operator workflow completion

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Design for operator trust: citations, control, speed; report buyer outcomes derived from operator usage. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around buyer metrics ≠ operator workflow completion: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Parallel discovery tracks: buyer (risk, cost, competitive pressure) vs operator (workflow, time, quality bar) — never conflate. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to buyer metrics ≠ operator workflow completion; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove buyer metrics ≠ operator workflow completion and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Buyer–user gap”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is buyer metrics ≠ operator workflow completion. I would start by parallel discovery tracks: buyer (risk, cost, competitive pressure) vs operator (workflow, time, quality bar) — never conflate. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

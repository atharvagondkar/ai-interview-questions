---
title: Exec sponsor vs operators discovery
group: Forward Deployed PM
order: 78
---
# Exec sponsor vs operators discovery

> Category: Discovery / stakeholders · Difficulty: medium · Company: — · Status: practice-style · Sourcename: ProductInterview — forward deployed PM interview guide

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your exec sponsor wants a transformation story; operators want their Tuesday-afternoon pain fixed. Run both conversations.

## Solution

### Points

- Exec: outcome, timeline, risk, board-level metric; operators: workflow shadowing, pain inventory, quick wins.
- Sequence: operator wedge wins create the exec story; exec mandate without operator value creates shelfware.
- Translate: report operator metrics in exec language (hours, cost, risk) without inflating.
- Watch for sponsor overpromising internally — align comms before announcement.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is two narratives, one deployment.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Exec sponsor                       Operators
transformation story               Tuesday-afternoon pain
outcome | timeline | risk          shadowing | pain inventory
        |                                   |
        v                                   v
Board-level metric                 Quick-win wedge workflow
        ^                                   |
        |                                   v
        +---- operator wins create the exec story ----+
                        |
                        v
Report hours/cost/risk in exec language, not inflated
Align comms before any internal announcement
```

## Deep dive — derivations, edge cases and decision rules

The sponsor and the operators are not disagreeing about facts; they are running different clocks. The exec sponsor's payoff is a step change visible within a planning cycle — cost ratio, headcount leverage, a board narrative — while the operator's payoff is the removal of a recurring Tuesday-afternoon friction, discounted heavily by every previous tool that promised transformation and delivered extra fields. Model realised transformation value as $V = W \times A \times S$, where $W$ is wedge value per operator, $A$ is adoption across the operator population, and $S$ is the scaling factor when the wedge generalises to adjacent workflows. Exec-first sequencing tries to raise $S$ by mandate before $W$ is proven, but mandate does not move $A$ if $W$ is negative for operators — it produces compliance theatre, where usage is reported and workarounds flourish. Operator-first sequencing proves $W$, which raises $A$ voluntarily, and the resulting usage data is precisely the evidence that makes the exec story credible rather than aspirational.

$$V = W \cdot A \cdot S, \qquad A = \frac{1}{1+e^{-(W-c)/k}}$$

The logistic form for adoption $A$, with $c$ the switching cost operators perceive and $k$ their heterogeneity, captures the cliff: small negative $W$ does not give small adoption, it gives near-zero adoption plus resentment that raises $c$ for the next attempt. Discovery therefore has two distinct instruments — sponsor interviews that elicit the board metric, deadline, and risk appetite, and operator shadowing that measures actual task time, interruption patterns, and workaround cost — and the PM's craft is translating between them without inflating either.

**Hypothetical worked example (illustrative only).** Suppose 140 claims operators each lose 50 minutes every Tuesday to a manual document chase, at a loaded ₹1,100 an hour: weekly pain is $140 \times (50/60) \times 1{,}100 \approx$ ₹1.28 lakh, or about ₹66 lakh a year. A wedge automating the chase costs a hypothetical ₹18 lakh to deploy and ₹6 lakh a year to run. Break-even adoption $A^*$ satisfies $A^* \times 66 = 6 + 18/3$ (amortising deployment over three years), so $A^* \approx 18\%$ of operators actually using it — a low bar that makes the wedge an easy yes. Contrast the sponsor's transformation framing: a hypothetical ₹4 crore programme across six departments needs, at the same per-operator value, roughly 850 operator-equivalents of realised saving to break even, which no single wedge supplies; presenting the wedge honestly as step one of a portfolio, with the next three wedges named and sized, is what keeps the exec narrative tethered. Sensitivity: if shadowing shows the pain is really 20 minutes, annual value falls to ₹26.6 lakh and break-even adoption rises to about $45\%$, changing the rollout from opt-in to champion-led.

Edge cases: the sponsor has already announced the transformation internally with dates — negotiate the announcement's specifics down to outcomes, and protect operators from being measured on a tool that does not exist yet. Operators' pain is real but strategically irrelevant — fix a cheap version for goodwill, but do not let it consume the wedge slot. The sponsor and operators want contradictory things, such as monitoring versus trust — surface the contradiction to the sponsor privately with adoption arithmetic, not in a joint meeting where operators go silent. A middle manager filters both directions — create a direct operator channel with the manager's knowledge, framed as protecting them from surprises.

Decision rules: if shadowing cannot name a weekly pain worth at least 30 minutes per operator, then keep discovering rather than building the sponsor's slide. If sponsor asks for a launch date before wedge metrics exist, then commit to a discovery readout date instead. If operator adoption stalls below 30% after four weeks despite positive $W$ in interviews, then suspect switching cost or manager resistance and investigate before adding features. If wedge value is proven, then bring the exec story within two weeks while evidence is fresh, with the scale-up portfolio priced.

### Sources
- [McKinsey — The science behind successful organizational transformations](https://www.mckinsey.com/capabilities/people-and-organization/our-insights/successful-transformations)
- [Amazon — Leadership Principles](https://www.aboutamazon.com/about-us/leadership-principles)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

two narratives, one deployment

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around two narratives, one deployment: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Exec: outcome, timeline, risk, board-level metric; operators: workflow shadowing, pain inventory, quick wins. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to two narratives, one deployment; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Sequence: operator wedge wins create the exec story; exec mandate without operator value creates shelfware. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Translate: report operator metrics in exec language (hours, cost, risk) without inflating. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove two narratives, one deployment and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Exec sponsor vs operators discovery”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is two narratives, one deployment. I would start by exec: outcome, timeline, risk, board-level metric; operators: workflow shadowing, pain inventory, quick wins. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

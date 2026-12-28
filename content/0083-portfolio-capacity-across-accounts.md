---
title: Portfolio capacity across accounts
group: Forward Deployed PM
order: 83
---
# Portfolio capacity across accounts

> Category: Prioritisation · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You support 6 accounts with 2 deployment engineers. How do you allocate and say no internally?

## Solution

### Points

- Tier accounts: strategic/expansion, stable, at-risk; allocate eng time by tier with explicit % caps.
- Productise repeated work (connectors, eval templates, playbooks) to cut per-account effort.
- Internal no: show trade-off matrix to leadership — account X delay vs account Y churn risk, in revenue terms.
- Protect slack for incidents; a fully allocated deployment team is a churn machine.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is capacity allocation by value and risk.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
6 accounts, 2 deployment engineers
                        |
                        v
Tier accounts: strategic/expansion | stable | at-risk
                        |
                        v
Allocate eng time by tier with explicit % caps
                        |
                        v
Productise repeats: connectors, eval templates, playbooks
                        |
                        v
Internal 'no' via trade-off matrix for leadership
   account X delay vs account Y churn risk (revenue terms)
                        |
                        v
Reserve slack for incidents (never 100% allocated)
```

## Deep dive — derivations, edge cases and decision rules

Six accounts and two engineers is a queueing problem disguised as a prioritisation debate. Each account generates planned work plus unplanned interrupts; if utilisation $\rho$ approaches 1, waiting time explodes nonlinearly. For a simple $M/M/1$-style approximation, expected queue wait scales as $\rho/(1-\rho)$ times mean service time, so moving from $\rho=0.80$ to $\rho=0.95$ multiplies the multiplier from $4$ to $19$. That derivation justifies protected slack mathematically: a fully allocated deployment team cannot absorb a go-live incident without silently delaying every other account, and the delay is convex, not proportional. Allocate by expected value at risk per engineer-week: for account $i$, score $S_i = (p_i^{\text{churn}} \cdot \mathrm{ARR}_i + p_i^{\text{expand}} \cdot \Delta\mathrm{ARR}_i)/h_i$, where $h_i$ is engineer hours required to move that probability. Fund accounts in descending $S_i$ until the planned-work budget is exhausted, reserving the remainder for interrupts, and re-score monthly because probabilities decay as milestones pass.

$$\rho = \frac{\lambda}{\mu}, \qquad W_q \propto \frac{\rho}{1-\rho} \cdot \frac{1}{\mu}$$

Here $\lambda$ is the arrival rate of deployment tasks and incidents and $\mu$ the completion rate; the formula is an approximation, but the convexity near saturation is the decision-relevant fact.

**Hypothetical sensitivity (invented numbers, distinct from the example above).** Two engineers give roughly 64 productive hours weekly after meetings. Reserve 25% slack, leaving 48 planned hours. Suppose account A risks ₹1.8 crore ARR with churn probability falling from $0.35$ to $0.15$ for 16 hours weekly over a quarter; expected protected value per weekly hour is $(0.20 \times 1.8\,\text{crore})/16 =$ ₹2.25 lakh per hour-week unit. Account B offers ₹60 lakh expansion, probability $0.30$ to $0.55$ for 12 hours: $(0.25 \times 60\,\text{lakh})/12 =$ ₹1.25 lakh. A outranks B despite B's growth story. Break-even: B wins only if its expansion probability gain exceeds $2.25 \times 12/60 = 0.45$, i.e. rises by 45 points, or if A's churn-risk reduction drops below $1.25 \times 16/180 \approx 0.11$. Show leadership exactly that threshold when they ask to swap priority.

Edge cases: one strategic logo may justify negative short-term $S_i$ for reference value, but price that explicitly as a marketing subsidy with an expiry date; an account consuming hours through customer-side indecision should be charged a readiness gate, not more engineering; context-switching across six accounts destroys throughput, so cap concurrent active accounts per engineer at two; a single engineer holding all knowledge of an account is a bus-factor risk, so pair on at-risk accounts even at apparent inefficiency; internal sales promises made without capacity checks need a visible queue, not private heroics.

Manage work-in-progress as visibly as money: each account gets one named owner, one current milestone, and an ageing counter for customer-blocked items, reviewed weekly in fifteen minutes. Ageing matters because a task blocked for three weeks is not consuming engineer hours yet still consumes credibility when the sponsor asks for progress. When two accounts collide in the same week, the tie-break is pre-agreed — go-live dates and contractual commitments first, expansion second, internal convenience last — so the engineers are never left negotiating priorities account by account under pressure.

Decision rules: if planned utilisation exceeds $80\%$ for two consecutive weeks, then freeze new commitments until slack is restored; if an account's $S_i$ falls below half the portfolio median for a month, then move it to a pooled, asynchronous tier with published response times; if interrupt load exceeds 35% of hours in a month, then fund productisation of the top repeated task before accepting another account; if leadership overrides the ranking, then record which account's milestone slips, in writing, with the revenue at risk; if one account requests over 40% of total capacity, then require executive sponsorship and a dated exit-to-standard plan.

### Sources

- [Google SRE Book: Dealing with Interrupts](https://sre.google/sre-book/dealing-with-interrupts/)
- [DORA software delivery performance metrics](https://dora.dev/guides/dora-metrics/)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

capacity allocation by value and risk

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Internal no: show trade-off matrix to leadership — account X delay vs account Y churn risk, in revenue terms. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around capacity allocation by value and risk: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Tier accounts: strategic/expansion, stable, at-risk; allocate eng time by tier with explicit % caps. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to capacity allocation by value and risk; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Productise repeated work (connectors, eval templates, playbooks) to cut per-account effort. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove capacity allocation by value and risk and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Portfolio capacity across accounts”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is capacity allocation by value and risk. I would start by tier accounts: strategic/expansion, stable, at-risk; allocate eng time by tier with explicit % caps. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

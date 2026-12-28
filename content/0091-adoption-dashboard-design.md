---
title: Adoption dashboard design
group: Forward Deployed PM
order: 91
---
# Adoption dashboard design

> Category: Metrics · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design the dashboard you review weekly with the customer sponsor. What is on it, what is deliberately not?

## Solution

### Points

- Outcome: task success, time saved, cost per resolution vs baseline.
- Adoption: active operators by team, workflow penetration, champion activity.
- Quality/trust: eval score trend, escalations, complaints, top failure themes with fix status.
- Not vanity: total queries, licences deployed, demo satisfaction — numbers that cannot trigger a decision.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is few numbers, each with an owner and action.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Weekly sponsor dashboard
+--------------------------------------------------+
| Outcome   task success | time saved | cost per   |
|           resolution vs baseline                 |
| Adoption  active operators by team | workflow    |
|           penetration | champion activity        |
| Quality   eval trend | escalations | complaints  |
|           top failure themes + fix status        |
+--------------------------------------------------+
Deliberately excluded: total queries, licences deployed,
demo satisfaction -- numbers that trigger no decision
```

## Deep dive — derivations, edge cases and decision rules

**Every tile is a ratio, and ratios lie through their denominators.** Task success, penetration, and escalation rate each divide by a population somebody chose: eligible tasks, licensed operators, attempted workflows, or completed sessions. If eligibility quietly expands to easier work, success rises with no real improvement; if only champions are counted as active, penetration flatters adoption. So each dashboard number needs a frozen definition, an owner, and the denominator printed beside it. Uncertainty matters at weekly cadence. For a proportion $p$ measured on $n$ tasks, the standard error is approximately

$$\mathrm{SE}(p) \approx \sqrt{\frac{p(1-p)}{n}}$$

which means a team with 40 tasks a week at $p=0.8$ carries a standard error near 6.3 percentage points: almost any weekly movement is noise. Aggregating such teams into red-amber-green theatre manufactures interventions. Better design borrows error-budget thinking: set a quality objective per slice, show burn over a rolling four weeks, and only escalate when the budget consumption rate, not a single noisy week, crosses a threshold. Simpson's paradox is the other trap — overall success can rise while every team gets worse, purely because volume shifts toward an easier team — so the sponsor view pairs the headline with the two or three largest slices and a mix-adjusted trend.

**Hypothetical sensitivity (invented numbers).** Suppose 14 teams run 2,640 eligible tasks a week, the dashboard and its weekly review cost ₹85,000 a month in analyst and sponsor time, and each avoided failed task saves ₹420 in rework. Break-even: the dashboard pays for itself if the decisions it triggers prevent $85{,}000 / 420 \approx 203$ failures a month, roughly 47 a week, equal to about 1.8 percentage points of weekly task volume. That is a low bar, but only if tiles actually trigger action; a dashboard nobody acts on has infinite cost per decision. Sensitivity cuts the other way for small teams: one team contributing 55 tasks cannot credibly show a 5-point improvement in a week, since its standard error alone is around 5.4 points at $p=0.8$, so its tile should show a four-week rolling rate with the sample size attached.

**Probes interviewers add.** *The sponsor wants an individual operator leaderboard?* Refuse the framing, not the sponsor: individual ranking invites gaming and punishes hard case-mix, so offer team-level rates with case-mix adjustment and coaching views for managers. *Adoption is up but outcomes are flat?* Penetration without success means the tool is being opened, not used; inspect workflow depth — tasks completed end-to-end inside the tool versus started and abandoned. *Which number do you remove first?* Anything with no decision attached for four consecutive reviews; total queries and licences deployed usually go first. *Baseline data is disputed by the customer?* Freeze a jointly signed baseline window, document exclusions, and show both series during any definition change rather than rewriting history.

**Decision rules.** If a tile has no named owner and pre-agreed action, then it does not go on the sponsor dashboard. If a slice has fewer than 100 tasks in the window, then show counts and a rolling rate, never a weekly percentage with traffic lights. If quality burn consumes more than 50% of the monthly error budget in the first two weeks, then pause expansion and fund the top failure theme. If headline success and mix-adjusted success move in opposite directions, then trust the adjusted series and investigate volume shifts before celebrating.

Design the review ritual alongside the tiles: start with the one number that moved outside its control limits, assign a single owner and a date, and close by checking last week's commitments before opening new ones. A dashboard reviewed as a narrated tour of every chart teaches the sponsor that nothing is urgent; a dashboard reviewed as exceptions and commitments teaches the opposite.

### Sources
- [Google SRE Workbook, Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [GOV.UK Service Manual, How to set performance metrics for your service](https://www.gov.uk/service-manual/measuring-success/how-to-set-performance-metrics-for-your-service)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

few numbers, each with an owner and action

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around few numbers, each with an owner and action: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Outcome: task success, time saved, cost per resolution vs baseline. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to few numbers, each with an owner and action; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Adoption: active operators by team, workflow penetration, champion activity. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove few numbers, each with an owner and action and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Adoption dashboard design”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is few numbers, each with an owner and action. I would start by outcome: task success, time saved, cost per resolution vs baseline. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

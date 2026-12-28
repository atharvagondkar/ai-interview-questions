---
title: Pilot-to-production success criteria
group: Forward Deployed PM
order: 77
---
# Pilot-to-production success criteria

> Category: Pilot design · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Define success criteria for a 6-week pilot that both sides will accept as the production decision gate.

## Solution

### Points

- Baseline + target per metric: task success, time saved, quality grade, adoption in pilot cohort, error budget.
- Representative users and real workload — no cherry-picked champions or synthetic tasks.
- Decision meeting pre-scheduled with go/no-go/extend options and pricing for production agreed in principle.
- Instrumentation from day one; weekly readouts so the final result is never a surprise.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is criteria agreed before the pilot, measured on real work.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Baseline measured (task success, time, quality, adoption)
                        |
                        v
6-week pilot: representative users, real workload
              instrumentation from day one
                        |
                        v
Weekly readouts (final result is never a surprise)
                        |
                        v
Pre-scheduled decision meeting
        +---------------+---------------+
        v               v               v
       GO            EXTEND           NO-GO
 production      new gate date     stop, evidence kept
 pricing agreed in principle before the pilot starts
```

## Deep dive — derivations, edge cases and decision rules

A pilot gate is a statistical decision disguised as a meeting, so design it like one: pre-register the primary metric, the minimum effect worth paying for, and the sample size that can detect it, before anyone sees results. For a binary task-success metric with baseline $p_0$ and target $p_1$, the per-arm sample needed at significance $\alpha$ and power $1-\beta$ grows with variance $p(1-p)$ and shrinks with the square of the effect $(p_1-p_0)^2$, which is why pilots promising to detect a 3-point improvement in six weeks usually cannot. Where randomisation is impossible, use the pilot cohort's own pre-period as baseline but discount for seasonality and Hawthorne effects, and say the discount out loud. Guardrails need error budgets, not vibes: define the tolerable rate of severe errors (wrong customer-facing output, permission leak) as a budget that, if exhausted, stops the pilot regardless of the primary metric — the same logic as an SLO, where the budget is $1-\text{SLO}$ over the window.

$$n \approx \frac{(z_{1-\alpha/2}+z_{1-\beta})^2\,[p_0(1-p_0)+p_1(1-p_1)]}{(p_1-p_0)^2}, \qquad \text{error budget}=1-\text{SLO}$$

Criteria should also separate leading from lagging measures: adoption in the pilot cohort and task completion move within six weeks, whereas cost-per-outcome and renewal intent lag, so gating production on a lagging metric guarantees an extension argument. Pre-agreeing production pricing in principle removes the second negotiation that otherwise reopens every criterion.

**Hypothetical worked example (illustrative only).** Suppose baseline task success is 62% and the customer will pay if the pilot reaches 72%, a 10-point lift. With $\alpha=0.05$ and 80% power, $n \approx (1.96+0.84)^2[0.62\cdot0.38+0.72\cdot0.28]/0.10^2 \approx 7.84 \times 0.437/0.01 \approx 343$ tasks per arm — feasible if the cohort does 120 eligible tasks a week, giving about 720 pilot tasks in six weeks. But if the negotiated target were 67%, the required $n$ roughly quadruples to about 1,370 per arm, exceeding the whole pilot volume; the honest move is to widen the gate to a confidence-interval rule ("lower bound above 62%") or extend duration. Break-even on value: if each extra success saves a hypothetical ₹900 and production costs ₹7 lakh a month at 3,000 tasks monthly, break-even lift is $700{,}000/(3{,}000\times900)\approx 26$ points — impossible — so either pricing, volume, or the value claim must change before the pilot starts, which is exactly what this arithmetic is for. Sensitivity: at ₹2,500 saved per success, break-even lift falls to about 9.3 points, matching the 72% target.

Edge cases: champions volunteer and inflate adoption — stratify the cohort by tenure and prior performance, and report the median user, not the best. The customer's workload is seasonal, so week six coincides with a peak — compare against the same weeks last year or a concurrent control team. Quality graders disagree — measure inter-rater agreement on a labelled subset and adjudicate before the gate, not during it. The pilot succeeds technically but the economic buyer changes — the pre-signed criteria and pricing memo is what survives personnel change.

Decision rules: if eligible task volume in week one is below 70% of plan, then extend the pilot clock immediately rather than judging on a thin sample. If the error budget is half-consumed by week two, then freeze scope expansion until the severe-error cause is fixed. If primary metric clears but adoption is below 50% of the cohort, then the decision is extend-with-adoption-plan, not go. If results land inside the pre-agreed grey zone, then the default is the cheaper reversible option — limited production with a 90-day re-gate — not an open-ended extension.

### Sources
- [Google SRE — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [NIST — AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

criteria agreed before the pilot, measured on real work

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around criteria agreed before the pilot, measured on real work: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Baseline + target per metric: task success, time saved, quality grade, adoption in pilot cohort, error budget. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to criteria agreed before the pilot, measured on real work; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Representative users and real workload — no cherry-picked champions or synthetic tasks. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove criteria agreed before the pilot, measured on real work and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Pilot-to-production success criteria”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is criteria agreed before the pilot, measured on real work. I would start by baseline + target per metric: task success, time saved, quality grade, adoption in pilot cohort, error budget. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

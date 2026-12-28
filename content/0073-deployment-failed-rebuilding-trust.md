---
title: Deployment failed — rebuilding trust
group: Forward Deployed PM
order: 73
---
# Deployment failed — rebuilding trust

> Category: Recovery / trust · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your deployment missed its success criteria and the sponsor has lost confidence. Recovery plan for the next 60 days?

## Solution

### Points

- Own it with data: what was promised, what happened, root causes incl. your team's part — no vendor-speak.
- Reset: smaller wedge, weekly joint review, shared dashboard, named owners both sides, explicit kill/continue criteria.
- Quick wins in the sponsor's priority workflow; put your best people on-site; executive-to-executive alignment.
- Commercial honesty: pause expansion talk, consider fee relief tied to milestones — trust before revenue.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is own the miss, shrink scope, over-communicate.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Missed success criteria; sponsor confidence lost
                        |
                        v
Own it with data: promised vs happened vs root causes
                        |
                        v
Reset: smaller wedge + named owners on both sides
       weekly joint review + shared dashboard
                        |
                        v
Quick win in sponsor's priority workflow (best people on site)
                        |
                        v
Kill / continue criteria checked jointly
                        |
                        v
Pause expansion; fee relief tied to milestones if needed
```

## Deep dive — derivations, edge cases and decision rules

Trust after a miss is not rebuilt by apology volume; it is rebuilt by shrinking the variance of what you promise next. Model the sponsor's belief as a posterior over your delivery reliability $\theta$: before the failure they held prior $\theta \sim \mathrm{Beta}(\alpha,\beta)$, and the missed criteria are $k$ failures in $n$ committed milestones, so the posterior mean falls to $(\alpha+n-k)/(\alpha+\beta+n)$. A grand relaunch adds many simultaneous milestones, so even a good team has a high chance of at least one visible miss, which the sponsor reads as confirmation. A narrow wedge with few, binary, jointly observed commitments reverses the arithmetic: each kept promise is a clean Bernoulli success that moves the posterior up without ambiguity about whether it counted. That is why the recovery unit should be a dated, observable commitment — a dashboard live Friday, a named workflow at an agreed accuracy on the customer's own cases — rather than a percentage improvement nobody can verify independently.

$$\Pr(\text{at least one miss}) = 1-\prod_{i=1}^{m}(1-p_i), \qquad \mathbb{E}[\theta\mid\text{data}]=\frac{\alpha+s}{\alpha+\beta+s+f}$$

With per-milestone miss probability $p_i=0.1$, ten parallel promises give $1-0.9^{10}\approx 65\%$ chance of another visible failure, whereas three sequential promises give only $27\%$ — scope reduction is variance reduction, not timidity. Sequence also matters commercially: fee relief should buy information, tying relief to milestones that reveal whether the root cause was data, workflow fit, or overpromising, because each cause implies a different 60-day plan and a different renewal conversation.

**Hypothetical worked example (illustrative only).** Suppose the failed deployment promised to automate 4,200 invoice exceptions a month and reached 2,600, and the reset wedge covers one plant handling 900 exceptions monthly at a fully loaded manual cost of ₹380 each. Recovery staffing — two forward-deployed engineers on site, weekly joint review, eval labelling — costs a hypothetical ₹6.5 lakh over 60 days. Break-even automation rate $a^*$ satisfies $2 \times 900 \times a^* \times 380 = 650{,}000$, so $a^* \approx 95\%$ of that plant's exceptions, which is unrealistic; the honest conclusion is that the wedge cannot pay for itself on labour alone and must be justified as buying renewal probability on a hypothetical ₹1.2 crore annual contract. If recovery lifts renewal probability from $35\%$ to $55\%$, expected value gained is $0.20 \times 1.2$ crore $=$ ₹24 lakh against ₹6.5 lakh cost, so it clears; if it lifts it only to $40\%$, the ₹6 lakh gain does not, and you should cut on-site staffing or exit gracefully. Sensitivity: halving manual cost to ₹190 doubles $a^*$ beyond feasibility, while doubling wedge volume to 1,800 a month halves it to about $48\%$.

Edge cases interviewers probe: the sponsor who caused the miss by withholding data — answer by documenting dependencies in the reset plan without litigating blame in the room, and make data delivery a named customer-side milestone. The champion has left — re-run discovery with the successor before re-promising anything, since inherited criteria may not be theirs. Operators quietly sabotage because the tool threatened headcount — surface this in private operator interviews and negotiate a no-layoff-linked success metric if that is the real blocker. The product genuinely cannot do the task — say so by day 30 with eval evidence and propose the smaller thing it can do, because a second overpromise is fatal whereas an honest rescope sometimes survives.

Decision rules: if the root cause is not identified with evidence within 10 days, then do not commit new dates — commit only the diagnostic. If wedge accuracy on the customer's golden set is below the pre-agreed bar at day 30, then trigger the kill/continue conversation yourself rather than waiting for the sponsor. If weekly joint reviews are cancelled twice by the sponsor, then treat confidence as gone and escalate executive-to-executive within 48 hours. If expansion is raised before two consecutive kept milestones, then defer it explicitly; selling into a trust deficit converts a recoverable miss into a churn story.

### Sources
- [Google SRE — Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/)
- [NIST — AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

own the miss, shrink scope, over-communicate

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to own the miss, shrink scope, over-communicate; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Reset: smaller wedge, weekly joint review, shared dashboard, named owners both sides, explicit kill/continue criteria. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Quick wins in the sponsor's priority workflow; put your best people on-site; executive-to-executive alignment. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around own the miss, shrink scope, over-communicate: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove own the miss, shrink scope, over-communicate and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Deployment failed — rebuilding trust”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is own the miss, shrink scope, over-communicate. I would start by own it with data: what was promised, what happened, root causes incl. your team's part — no vendor-speak. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

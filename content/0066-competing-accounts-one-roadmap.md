---
title: Competing accounts, one roadmap
group: Forward Deployed PM
order: 66
---
# Competing accounts, one roadmap

> Category: Roadmap / stakeholders · Difficulty: very hard · Company: Sierra (take-home pattern) · Status: single report · Sourcename: ProductInterview — Sierra Agent PM loop

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Three strategic accounts demand three different features; you can build one this quarter. How do you prioritise and communicate?

## Solution

### Points

- Score: revenue/renewal at risk, logo/segment value, % of other accounts who benefit, build+maintain cost, workaround quality.
- Prefer the feature that generalises as platform/config over bespoke one-off; bespoke only with lighthouse justification.
- Communication: tell losing accounts early, with workaround, timeline honesty and what you will do instead (services, config, partner).
- Protect core roadmap: cap account-driven work %; escalate pattern to product leadership with evidence across accounts.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is account value × generalisability × strategic fit.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Account A feature ----+
Account B feature ----+--> Score each request
Account C feature ----+    revenue at risk | segment value
                           other-account benefit | build+maintain
                           workaround quality
                                  |
                                  v
                    Generalises as platform/config?
                       yes /              \ no
                          v                v
                    Build this quarter   Lighthouse case only?
                          |                yes: justify / no: defer
                          v
        Losing accounts told early: workaround + honest timeline
                          |
                          v
              Cap account-driven roadmap %; escalate pattern
```

## Deep dive — derivations, edge cases and decision rules

### Price each demand as expected value per scarce week

Three strategic accounts each argue urgency; your job is to convert advocacy into comparable economics. For feature $i$, define $\Delta p_i$ as the change in renewal probability if it ships this quarter, $A_i$ as annual recurring revenue genuinely at risk (not total contract value), $S_i$ as spillover value from other accounts reusing it, $M_i$ as the present value of maintenance and support the feature creates, and $D_i$ as build duration in team-weeks. A defensible ranking statistic is

$$ V_i = \frac{\Delta p_i A_i + S_i - M_i}{D_i} $$

This is the logic behind cost-of-delay sequencing: value destroyed per week of delay, divided by job size. Two corrections separate a strong answer from a spreadsheet recital. First, $\Delta p_i$ must be elicited as a counterfactual — "what happens at renewal if this slips one quarter, given the workaround we will fund?" — because account teams systematically overstate churn risk for their own feature. Second, $S_i$ should be discounted by evidence: count only accounts that have asked for the same capability in writing or share the same workflow shape, multiplied by their own adoption probability, not the whole customer base. Bespoke work also carries a precedent cost: every one-off branch raises the price of every future upgrade, which belongs inside $M_i$ even when engineering cannot estimate it precisely.

### Hypothetical sensitivity: when does the loudest account lose?

Hypothetical example, invented numbers: Account A wants a bespoke export, $A_A = \$900{,}000$ at risk, $\Delta p_A = 0.10$, no spillover, $M_A = \$60{,}000$, $D_A = 6$ weeks, giving $V_A = (90{,}000 - 60{,}000)/6 = \$5{,}000$ per week. Account B wants configurable approval rules, $A_B = \$400{,}000$, $\Delta p_B = 0.15$, spillover from five similar accounts valued at \$150,000, $M_B = \$20{,}000$, $D_B = 5$ weeks, giving $V_B = (60{,}000 + 150{,}000 - 20{,}000)/5 = \$38{,}000$ per week. Account C's integration yields $V_C = \$12{,}000$ per week on the same basis. B wins decisively despite the smaller logo. Break-even check: A would need $\Delta p_A$ above $(38{,}000 \times 6 + 60{,}000)/900{,}000 \approx 0.32$ — a 32-point renewal swing from one export — before it beats B, which forces the conversation onto evidence for that claim rather than seniority of the requester. If B's spillover were zero, $V_B$ falls to \$8,000 per week and C wins, showing exactly which assumption to validate with the other five accounts before committing.

### Probes interviewers use here

- "The biggest account threatens to churn tomorrow." Separate deadline theatre from contractual reality: check renewal date, termination clauses and who signed the threat; offer a dated workaround and executive session, not an instant roadmap rewrite.
- "All three features are 'must-haves'." Force ranking inside each account — ask each sponsor what they would trade away — because unranked must-haves carry no information.
- "Sales already promised two of them." Name the governance failure, honour or renegotiate explicitly with the customers, and install a promise-approval gate; quietly absorbing both promises destroys the quarter.
- "What about building a thin version of each?" Viable only if each thin slice independently unblocks renewal; three half-features that satisfy nobody is the worst cell in the matrix.

### Decision rules

- If a feature's spillover is claimed but fewer than three other accounts confirm the need in writing, then score $S_i = 0$ until they do.
- If account-driven work would exceed roughly 30% of quarterly capacity, then escalate to product leadership with the $V_i$ table rather than deciding inside the account team.
- If $\Delta p_i$ cannot be evidenced beyond one stakeholder's assertion, then cap it at 0.10 for ranking purposes.
- If you decline an account, then deliver the no within one week, paired with a funded workaround and a named re-evaluation date; a slow no costs more trust than a fast one.

### Sources

- [Scaled Agile Framework, Weighted Shortest Job First](https://framework.scaledagile.com/wsjf/)
- [Intercom, RICE prioritization framework for product managers](https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

account value × generalisability × strategic fit

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to account value × generalisability × strategic fit; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Prefer the feature that generalises as platform/config over bespoke one-off; bespoke only with lighthouse justification. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Communication: tell losing accounts early, with workaround, timeline honesty and what you will do instead (services, config, partner). Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around account value × generalisability × strategic fit: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove account value × generalisability × strategic fit and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Competing accounts, one roadmap”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is account value × generalisability × strategic fit. I would start by score: revenue/renewal at risk, logo/segment value, % of other accounts who benefit, build+maintain cost, workaround quality. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

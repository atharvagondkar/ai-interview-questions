---
title: Value-based expansion pricing
group: Forward Deployed PM
order: 92
---
# Value-based expansion pricing

> Category: Commercial · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Account loves the wedge. Design expansion: new teams/use cases and pricing that captures value without killing trust.

## Solution

### Points

- Expansion map: adjacent teams with same workflow, new use cases ranked by value × readiness.
- Pricing: per resolved outcome / per active operator with caps; avoid per-seat shelfware incentives.
- Proof before pitch: wedge ROI co-signed; expansion pilot with its own success criteria.
- Guard trust: no surprise usage bills; true-up transparency monthly.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is expand on proven value, price on outcomes.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Wedge loved + ROI co-signed by customer
                        |
                        v
Expansion map: adjacent teams, same workflow first
new use cases ranked by value x readiness
                        |
                        v
Expansion pilot with its own success criteria
                        |
                        v
Pricing: per resolved outcome / per active operator
         with caps (not per-seat shelfware)
                        |
                        v
Monthly true-up transparency; no surprise usage bills
```

## Deep dive — derivations, edge cases and decision rules

**Outcome pricing is a risk-sharing contract disguised as a price list.** The customer wants predictability, the vendor wants upside, and both sides can game the definition of a resolved outcome. A defensible structure is a two-part tariff with a collar: a platform fee covering fixed delivery cost, plus a per-outcome charge tied to verified value, bounded below and above so neither side faces ruinous variance. Formally, monthly price can be written as

$$P = F + \min\!\big(P_{\max},\ \max(P_{\min},\ \alpha \hat{V})\big)$$

where $F$ is the platform fee, $\hat{V}$ is measured value created that month, $\alpha$ the vendor's capture share, and $P_{\min}, P_{\max}$ the floor and cap. The derivation that matters in negotiation is who bears which risk: pure per-seat pricing puts adoption risk on the customer and rewards shelfware; pure per-outcome pricing puts volume and attribution risk on the vendor and tempts cherry-picking easy cases. The collar splits both. Attribution must be contractual, not vibes: define the outcome event, the deduplication window, exclusions for customer-caused failures, and the audit right to sample resolutions. Finance will also care that variable consideration is constrained until reversal risk is low, so recognising outcome revenue before the true-up is settled creates restatement risk.

**Hypothetical sensitivity (invented numbers).** Imagine expansion into three adjacent teams producing 26,000 verified resolutions a month, each worth ₹310 in avoided handling cost, so gross value $\hat{V}$ is ₹80.60 lakh. Price at ₹95 per resolution with a ₹22 lakh cap gives ₹22 lakh, a capture share near 27% of value. Vendor variable cost is ₹38 per resolution and fixed delivery cost ₹4 lakh monthly, so break-even volume is $400{,}000 / (95 - 38) \approx 7{,}018$ resolutions — comfortably below forecast. Now stress it: if the customer's finance team revalues a resolution at ₹190 rather than ₹310, gross value falls to ₹49.40 lakh and the same ₹22 lakh bill is a 45% capture share, which will feel extractive at renewal even though nothing operational changed. The sensitivity shows why the contract should fix the value-per-outcome methodology, with scheduled re-benchmarking, instead of fixing only the price.

**Probes interviewers add.** *Procurement benchmarks you against a cheaper per-seat rival?* Convert both offers to cost per verified resolution at the customer's own volumes, including unused seats, and let the arithmetic argue. *The customer routes only trivial cases to you and keeps hard ones in-house?* Price by case-complexity band, or require a representative case mix in the expansion pilot. *Usage spikes 3× in a campaign month?* The cap and a pre-agreed overage rate prevent bill shock, while a monthly true-up statement shows the running total before invoice day. *Expansion team has a different workflow and champion?* Treat it as a new wedge with its own success criteria; borrowed ROI from the first team does not transfer automatically.

**Decision rules.** If capture share $\alpha$ would exceed 35% of verified value at expected volume, then lower the unit price or raise the value proof before signing. If verified resolutions fall below break-even volume for two consecutive months, then renegotiate scope rather than discounting blindly. If outcome-definition disputes exceed 2% of sampled resolutions, then pause expansion billing until the definition and audit process are repaired. If a new team lacks a named champion and baseline, then sell a paid pilot with exit criteria instead of an enterprise expansion.

Expansion sequencing also protects price integrity: sell the adjacent team only after the first team's value has survived a finance review, because an unvalidated ROI claim repeated across three teams becomes three times the credibility exposure. Referenceable proof inside the same account, with the customer's own numbers, is worth more than a discount offered to accelerate signature.

### Sources
- [IFRS Foundation, IFRS 15 Revenue from Contracts with Customers](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs15.html)
- [Stripe Documentation, Model usage-based pricing](https://docs.stripe.com/billing/subscriptions/usage-based-legacy/pricing-models?locale=en-GB)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

expand on proven value, price on outcomes

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around expand on proven value, price on outcomes: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Expansion map: adjacent teams with same workflow, new use cases ranked by value × readiness. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to expand on proven value, price on outcomes; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Pricing: per resolved outcome / per active operator with caps; avoid per-seat shelfware incentives. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Proof before pitch: wedge ROI co-signed; expansion pilot with its own success criteria. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove expand on proven value, price on outcomes and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Value-based expansion pricing”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is expand on proven value, price on outcomes. I would start by expansion map: adjacent teams with same workflow, new use cases ranked by value × readiness. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

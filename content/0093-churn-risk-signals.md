---
title: Churn risk signals
group: Forward Deployed PM
order: 93
---
# Churn risk signals

> Category: Account health · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Which signals tell you an account will churn in two quarters, and what do you do at each signal?

## Solution

### Points

- Usage: active operators declining, champion departure, workflow penetration stalled.
- Quality: eval drift, escalation/complaint rise, unresolved failure themes ageing.
- Relationship: sponsor disengagement, QBR cancellations, procurement-only contact.
- Playbook per signal: executive reset, re-wedge, commercial restructure, honest exit — with dates and owners.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is leading indicators, not renewal-week surprises.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Churn signals (two quarters out)
 Usage: active operators falling, champion left,
        workflow penetration stalled
 Quality: eval drift, escalations/complaints rising,
        failure themes ageing unresolved
 Relationship: sponsor disengaged, QBRs cancelled,
        contact narrowed to procurement
                        |
                        v
Playbook per signal, with dates and owners:
executive reset | re-wedge | commercial restructure
honest exit if value is not there
```

## Deep dive — derivations, edge cases and decision rules

**Churn is a hazard process, not a renewal-week event.** Accounts do not decide on the renewal date; they drift, and the drift is censored — many accounts simply have not churned yet. That is why survival thinking beats a static red-amber-green score. In a Cox proportional-hazards framing, an account's instantaneous churn risk is

$$h(t \mid x) = h_0(t)\,\exp(\beta_1 x_1 + \beta_2 x_2 + \cdots + \beta_k x_k)$$

where $h_0(t)$ is the baseline hazard over contract age and each $\exp(\beta_i)$ is a hazard ratio: champion departure might multiply hazard by 2.1, a 30% fall in weekly active operators by 1.8, two cancelled QBRs by 1.6. Multiplicative hazards explain why individually mild signals compound into danger when they co-occur. The second derivation is base-rate discipline. A signal's usefulness depends on positive predictive value, $\mathrm{PPV} = \frac{\mathrm{Se}\,\pi}{\mathrm{Se}\,\pi + (1-\mathrm{Sp})(1-\pi)}$, with prevalence $\pi$, sensitivity $\mathrm{Se}$, and specificity $\mathrm{Sp}$. With low churn prevalence, even a good signal flags many healthy accounts, so intervention cost must be matched to PPV rather than to how alarming the flag feels. Calibration matters as much as ranking: if accounts scored 30% churn at 12%, the playbook thresholds built on 30% will over-spend.

**Hypothetical sensitivity (invented numbers).** Take a portfolio of 240 accounts with 9% expected churn over two quarters. A combined signal — usage decline plus sponsor disengagement — has 68% sensitivity and 82% specificity. Its PPV is $\frac{0.68 \times 0.09}{0.68 \times 0.09 + 0.18 \times 0.91} \approx 27.2\%$, so roughly three of four flagged accounts would have renewed anyway. If a save play costs ₹1.80 lakh per flagged account, retained margin is ₹24 lakh, and the play rescues 25% of true would-be churners, expected benefit per flag is $0.272 \times 0.25 \times 24 \approx ₹1.63$ lakh — below cost. Break-even requires PPV of at least $1.80 / (0.25 \times 24) = 30\%$, or rescue efficacy of about 27.6% at the current PPV. That arithmetic argues for a cheaper first-touch play for flagged accounts and reserving the expensive executive reset for accounts with compounding signals.

**Probes interviewers add.** *Usage falls every December — churn signal or seasonality?* Compare against the account's own seasonal baseline and peer cohort, not a flat threshold. *Champion leaves but usage rises?* Treat it as relationship risk, not product risk: map the successor within two weeks and re-sell the value story before budget review. *Procurement becomes the only contact?* That often means value is no longer being witnessed by operators; get back to workflow metrics with the operating team or expect a price-only renewal. *Your model uses support-ticket sentiment that leaks the outcome?* Features recorded after a cancellation notice inflate offline accuracy and are useless live; enforce point-in-time feature cutoffs.

**Decision rules.** If estimated two-quarter churn probability exceeds 30% with at least two independent signal families present, then trigger an executive reset within ten business days. If usage falls more than 25% against the seasonal baseline for four straight weeks, then run a re-wedge diagnostic before discussing commercials. If PPV of a signal stays below 20% over a rolling two quarters, then downgrade it to monitoring and stop spending save-play budget on it. If no operator-level sponsor has attended in 60 days, then escalate relationship risk even when usage looks healthy.

Separate saveability from risk in the playbook: an account can be high-risk and low-saveability when the workflow itself has been abandoned, and pouring executive time there starves accounts where a fixable quality problem is the whole story. Score both dimensions, spend where expected retained margin per hour of effort is highest, and let honest exits happen early enough to protect the reference.

### Sources
- [lifelines documentation, Survival regression](https://lifelines.readthedocs.io/en/latest/Survival%20Regression.html)
- [scikit-learn documentation, Probability calibration](https://scikit-learn.org/stable/modules/calibration.html)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

leading indicators, not renewal-week surprises

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Usage: active operators declining, champion departure, workflow penetration stalled. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to leading indicators, not renewal-week surprises; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Quality: eval drift, escalation/complaint rise, unresolved failure themes ageing. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Relationship: sponsor disengagement, QBR cancellations, procurement-only contact. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove leading indicators, not renewal-week surprises and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Churn risk signals”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is leading indicators, not renewal-week surprises. I would start by usage: active operators declining, champion departure, workflow penetration stalled. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

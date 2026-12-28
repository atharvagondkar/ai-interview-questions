---
title: Bank deployment compliance (FDPM)
group: Forward Deployed PM
order: 89
---
# Bank deployment compliance (FDPM)

> Category: Fintech / deployment · Difficulty: very hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Deploy an AI assistant inside a retail bank. Stakeholders, controls and rollout sequence?

## Solution

### Points

- Stakeholders: business, risk/compliance, model risk, infosec, audit, works council/union where relevant — map approval gates early.
- Controls: model inventory/validation, data lineage, PII handling, human accountability per decision type, record retention.
- Rollout: internal staff assist → supervised customer-facing narrow intents → expand on evidence; regulator-ready documentation throughout.
- Metrics: resolution, complaint rate, vulnerable-customer handling, audit findings — quality over deflection.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is regulator, risk and audit are users too.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Stakeholders mapped first: business | risk/compliance
model risk | infosec | audit | works council if relevant
                        |
                        v
Controls: model inventory/validation, data lineage
PII handling, human accountability, record retention
                        |
                        v
Stage 1: internal staff assist
                        |
                        v
Stage 2: supervised customer-facing, narrow intents
                        |
                        v
Stage 3: expand on evidence; regulator-ready docs throughout
Metrics: resolution, complaints, vulnerable-customer handling
```

## Deep dive — derivations, edge cases and decision rules

**Tier by consequence, not by channel.** A retail-bank assistant is not one deployment; it is a portfolio of decision types with different blast radii. Explaining a fee, resetting a password, recommending a product, and declining credit differ in reversibility, regulatory exposure, and who must be accountable. Score each intent on expected harm, $H = V \times e_s \times L \times (1-d)$, where $V$ is monthly volume, $e_s$ the error rate in the worst relevant slice $s$ (not the average), $L$ loss or remediation cost per error, and $d$ the probability a human or control catches it before customer impact. This derivation explains why a 98%-accurate assistant can still be undeployable: if the 2% concentrates in vulnerable customers, disputed transactions, or advice-like answers, $e_s$ and $L$ dominate. Validation sample size follows from the defect rate you must rule out. To claim, with confidence $\gamma$, that a critical-defect rate is below $p_{\max}$ after seeing zero such defects, you need roughly

$$n \ge \frac{\ln(1-\gamma)}{\ln(1-p_{\max})}$$

so $\gamma=0.95$ and $p_{\max}=0.005$ require about 598 clean, representative cases for that slice alone. That arithmetic forces prioritisation: you cannot validate every intent to the same depth, so high-$H$ intents get large stratified sets, pre-approved wording, and human sign-off, while low-$H$ intents get sampling and monitoring. Model-risk governance adds the lifecycle wrapper: inventory entry, intended-use statement, independent validation, change control, and ongoing monitoring, because a vendor model update is a new model for risk purposes even if the product name is unchanged.

**Hypothetical sensitivity (invented numbers).** Suppose staff-assist handles 38,000 enquiries a month, saves 4.5 minutes each, and loaded staff time costs ₹9 per minute, so gross saving is $38{,}000 \times 4.5 \times 9 = ₹15.39$ lakh monthly. Variable serving and review cost is ₹12.50 per enquiry against ₹40.50 saved, leaving ₹28 contribution; fixed platform, validation, and audit-evidence costs are ₹9.60 lakh a month. Break-even volume is therefore $960{,}000 / 28 \approx 34{,}286$ enquiries a month, only 10% below plan. If review sampling must double for a new intent and variable cost rises to ₹19, contribution falls to ₹21.50 and break-even jumps to about 44,651 enquiries, above forecast volume — the compliant version loses money until volume or automation of evidence improves. Present that sensitivity before promising expansion.

**Probes interviewers add.** *The vendor silently upgrades the model — what breaks?* Answer: version pinning, contractual change notice, regression on the golden set, and re-approval proportionate to materiality; silent drift invalidates prior validation. *A customer pastes instructions hidden in a statement PDF?* Treat retrieved documents as untrusted data, separate instructions from content, restrict tools, and log provenance. *Complaints rise while resolution improves?* Resolution is being bought with wrong or pressured answers; slice complaints by intent and vulnerability flag and pause the offending intent, not necessarily the whole assistant. *Who is accountable when the assistant misstates a fee?* A named bank owner, because outsourcing the model does not outsource accountability to the regulator or customer.

**Decision rules.** If an intent can move money, change credit outcomes, or give personalised advice, then require human approval until slice-level critical defects stay below 0.5% over at least 600 representative cases. If any protected or vulnerable slice trails the overall success rate by more than 5 percentage points, then block expansion of that intent even when the headline metric is green. If complaint rate per 1,000 assisted contacts exceeds the pre-launch baseline for two consecutive weeks, then roll back to staff-assist for the implicated intents. If evidence for data lineage, retention, or deletion cannot be produced within one business day, then treat the control as absent and stop customer-facing rollout.

One more sequencing point earns marks: run the internal staff-assist stage long enough to collect disagreement data between bankers and the assistant, because those disagreements, reviewed weekly with compliance, become both the golden set and the audit trail. A launch plan that cannot show who overruled the assistant, how often, and with what outcome will struggle under examination even if customer metrics look strong.

### Sources
- [Federal Reserve, Supervisory Guidance on Model Risk Management](https://www.federalreserve.gov/frrs/guidance/supervisory-guidance-on-model-risk-management.htm)
- [NIST, Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

regulator, risk and audit are users too

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Rollout: internal staff assist → supervised customer-facing narrow intents → expand on evidence; regulator-ready documentation throughout. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around regulator, risk and audit are users too: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Stakeholders: business, risk/compliance, model risk, infosec, audit, works council/union where relevant — map approval gates early. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to regulator, risk and audit are users too; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove regulator, risk and audit are users too and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Bank deployment compliance (FDPM)”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is regulator, risk and audit are users too. I would start by stakeholders: business, risk/compliance, model risk, infosec, audit, works council/union where relevant — map approval gates early. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

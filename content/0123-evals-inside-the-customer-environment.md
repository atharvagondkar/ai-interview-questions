---
title: Evals inside the customer environment
group: Forward Deployed Engineering
order: 123
---
# Evals inside the customer environment

> Category: Evals / deployment · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Customer data cannot leave their boundary, but you must prove quality. Design in-boundary evaluation.

## Solution

### Points

- Golden set built and stored inside boundary with customer SMEs; harness runs in their VPC.
- Report aggregates/slices out (with approval), never raw cases; failure review happens on-site/in-boundary.
- Synthetic cases for edge coverage where real data is sensitive.
- Release gate: same thresholds as cloud product, evidenced per deployment.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is eval harness travels to the data.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Customer boundary (data never leaves)
+------------------------------------------------------+
| Golden set built + stored inside, with customer SMEs |
| Eval harness runs in their VPC                       |
| Failure review on-site / in-boundary                 |
| Synthetic cases cover sensitive edge cases           |
+------------------------------------------------------+
                        |
                        v
Aggregates/slices reported out only with approval
                        |
                        v
Release gate: same thresholds as cloud, evidenced locally
```

## Deep dive — derivations, edge cases and decision rules

**The binding constraint is statistical, not architectural.** Moving the harness inside the boundary solves data egress, but the release gate still needs enough labelled cases to distinguish a real regression from noise. For a pass rate near $p$, the labelled sample needed for margin $e$ at 95% confidence is approximately

$$n \approx \frac{z^2\,p(1-p)}{e^2}, \qquad z \approx 1.96$$

At $p=0.85$ and $e=0.02$, that is $3.8416 \times 0.1275 / 0.0004 \approx 1{,}225$ cases for the headline number alone. Slices are where in-boundary evals quietly fail: a critical slice with only 150 cases has margin $1.96\sqrt{0.85\times0.15/150} \approx 5.7$ percentage points, so a "pass" there is nearly uninformative. The design consequence is to budget SME labelling by slice risk, oversampling rare-but-severe categories and reporting confidence intervals, not point scores. Aggregates leaving the boundary need the dual protection: small cells can re-identify the underlying cases, so slice results below a minimum cell size are suppressed or pooled, and the customer approves the exact aggregate schema before the first run — the egress contract is part of the eval design, not an afterthought.

**Hypothetical sensitivity (invented numbers).** Suppose the golden set holds 1,800 cases and customer SMEs need 6 minutes per case to label, at a loaded ₹1,200 per hour. Labelling costs $1{,}800 \times 0.1 \times 1{,}200 = ₹216{,}000$ per full refresh. Suppose each release gated by this set avoids, in expectation, one bad deployment per year costing ₹1.5 million in rollback, rework and customer remediation, and the set is refreshed twice a year for ₹432,000. Break-even is $432{,}000/1{,}500{,}000 \approx 0.29$ avoided bad releases per year — the set pays if it stops roughly one bad release every three and a half years. Sensitivity: if labelling time doubles to 12 minutes because the rubric is ambiguous, annual cost becomes ₹864,000 and break-even rises to 0.58 avoided releases per year, which argues for fixing rubric clarity and double-labelling only a 10% overlap sample for agreement checks rather than labelling everything twice.

**Probes interviewers add.** "Your judge model runs inside too — who evaluates the judge?" Answer: a frozen judge version, calibrated against SME labels on an overlap sample each release, with drift in judge–human agreement itself gated. "Golden cases leak into prompts or fine-tuning?" Answer: access-controlled storage, canary strings, and a held-out refresh slice the builders never see. "SMEs disagree with each other?" Answer: measure inter-rater agreement, adjudicate disagreements into rubric clarifications, and treat persistent disagreement as a product-spec bug, not label noise. "Customer wants raw failures sent to your cloud for debugging?" Answer: refuse by design; reproduce with synthetic analogues or debug in-boundary, because one exception voids the trust the architecture bought.

Sampling design deserves one more pass: stratify by the dimensions the customer actually fears — document type, language, region, customer segment, adversarial phrasing — and allocate labels proportionally to risk rather than traffic, since traffic-proportional sampling spends the budget re-confirming the easy majority. Refresh cadence matters as much as size; a golden set frozen at launch slowly stops representing production as documents, policies and user behaviour move, so schedule partial refreshes that replace a fraction of cases each cycle while retaining an anchor subset for trend comparability across releases.

**Decision rules.** If a release-critical slice has $n < 200$, then report it as directional only and block claims of slice-level parity. If the lower 95% confidence bound sits below the ship threshold, then the release does not ship, however good the point estimate looks. If any exported aggregate cell covers fewer than 30 cases, then suppress or pool it before it leaves. If judge–human agreement drops below 85% on the overlap sample, then freeze automated gating until recalibrated.

### Sources

- [Inspect — UK AI Security Institute evaluation framework](https://inspect.aisi.org.uk/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

eval harness travels to the data

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around eval harness travels to the data: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Golden set built and stored inside boundary with customer SMEs; harness runs in their VPC. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to eval harness travels to the data; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Report aggregates/slices out (with approval), never raw cases; failure review happens on-site/in-boundary. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Synthetic cases for edge coverage where real data is sensitive. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where eval harness travels to the data needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Evals inside the customer environment”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is eval harness travels to the data. I would start by golden set built and stored inside boundary with customer SMEs; harness runs in their VPC. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

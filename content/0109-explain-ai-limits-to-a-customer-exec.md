---
title: Explain AI limits to a customer exec
group: Forward Deployed Engineering
order: 109
---
# Explain AI limits to a customer exec

> Category: Customer communication · Difficulty: medium · Company: — · Status: interviewer-published · Sourcename: Khyati Thakur — LinkedIn FDE interview questions (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Explain to a non-technical customer executive what the AI system can and cannot do, without overselling or underselling.

## Solution

### Points

- Use their workflow examples: three things it does reliably, three it must not do alone, with measured accuracy.
- Translate error rate into operational terms: 'of 1,000 cases, ~30 need human review; here's the review design'.
- Commitments: monitoring, thresholds, escalation, improvement plan with dates.
- Leave-behind one-pager the exec can forward internally without distortion.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is concrete examples and error rates, not hype or hedging.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Customer exec (non-technical)
                        |
                        v
Their workflow examples: 3 things done reliably,
3 things it must not do alone, each with measured accuracy
                        |
                        v
Error rate in operational terms:
'of 1,000 cases, ~30 need human review' + review design
                        |
                        v
Commitments: monitoring, thresholds, escalation,
improvement plan with dates
                        |
                        v
One-pager leave-behind the exec can forward undistorted
```

## Deep dive — derivations, edge cases and decision rules

An executive does not need a lecture on transformers; they need three numbers they can repeat in a board meeting without distortion: how often it is right, what a mistake costs, and what happens then. The honest unit is the error budget. If measured accuracy is $\hat{p}$ on $n$ representative cases, the uncertainty is roughly $\pm 1.96\sqrt{\hat{p}(1-\hat{p})/n}$, so "94% accurate" from 800 cases really means 94% ± 1.6 points — say the range out loud before the exec discovers it in production. Then convert accuracy into operations with selective prediction: the system auto-handles a coverage fraction $c$ of cases at high accuracy and routes the rest to humans, trading coverage against residual risk. The routing threshold itself comes from expected loss, not from a vendor default: send a case to a human whenever

$$P(\text{error} \mid \text{case}) \times C_{error} > C_{review}$$

This one inequality reframes the whole conversation. The question stops being "is the AI good enough?" (unanswerable in the abstract) and becomes "for which cases is a mistake cheaper than a review?" — a business judgement the executive owns, with engineering supplying the probabilities. It also explains why the same system can be obviously deployable for drafting internal summaries and obviously undeployable for denying customer claims: $C_{error}$ differs by orders of magnitude while the model is identical.

**Hypothetical sensitivity (illustrative numbers only).** Suppose the system processes 12,000 supplier invoices a week, human review costs a hypothetical ₹120 per invoice, and a wrong auto-approval costs ₹6,000 on average in overpayment recovery and audit time. The break-even error probability is $120/6{,}000 = 2\%$: auto-approve only cases the system is at least 98% likely to have right. If calibration shows the top 70% of cases by confidence are 99.2% accurate and the remainder 88%, you auto-handle 8,400 invoices with ~67 expected errors costing ~₹4.0 lakh, versus reviewing all 12,000 for ₹14.4 lakh — while reviewing only the risky 3,600 costs ₹4.32 lakh and removes most of the error tail. Sensitivity: if error cost were only ₹600 (easily reversible), the threshold relaxes to 20% error probability and near-full automation wins; if a regulator fines each error ₹60,000, the threshold tightens to 0.2% and almost nothing should auto-approve. Same model, three different correct answers — that is the sentence that earns executive trust.

Edge cases interviewers probe: "The exec asks for a guarantee it will never hallucinate" — decline the guarantee, offer the measured rate, the containment design, and the monitoring that catches drift; a vendor who guarantees is the risk. "A competitor claims 99.9%" — ask: on whose cases, measured how, with what review rate hidden underneath? "One embarrassing failure reaches the CEO" — pre-agree the incident path and show the failure was inside the stated error budget or trigger the improvement plan; surprise, not error, destroys confidence. "Legal wants every output reviewed" — price that choice with the inequality so the cost of caution is explicit. "Can it replace the team?" — show coverage honestly: it absorbs the routine 70%, which changes the team's work toward exceptions rather than eliminating judgement.

Decision rules: if you cannot state accuracy with a sample size and a date, do not quote it to an executive. If $C_{error}/C_{review}$ exceeds ~50, lead with the review design, not the model. If the exec's use case is irreversible or regulated, present human-in-command as the product and automation as assistance. If measured accuracy on their cases trails the demo by more than 5 points, say so in the first meeting and present the data-fix plan. If the one-pager cannot survive being forwarded without you in the room, rewrite it until the caveats travel with the claims.

### Sources

- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- Google PAIR, People + AI Guidebook: https://pair.withgoogle.com/guidebook/

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

concrete examples and error rates, not hype or hedging

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around concrete examples and error rates, not hype or hedging: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Use their workflow examples: three things it does reliably, three it must not do alone, with measured accuracy. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to concrete examples and error rates, not hype or hedging; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Translate error rate into operational terms: 'of 1,000 cases, ~30 need human review; here's the review design'. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Commitments: monitoring, thresholds, escalation, improvement plan with dates. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where concrete examples and error rates, not hype or hedging needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Explain AI limits to a customer exec”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is concrete examples and error rates, not hype or hedging. I would start by use their workflow examples: three things it does reliably, three it must not do alone, with measured accuracy. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

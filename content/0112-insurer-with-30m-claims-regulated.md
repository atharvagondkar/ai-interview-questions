---
title: Insurer with 30M claims, regulated
group: Forward Deployed Engineering
order: 112
---
# Insurer with 30M claims, regulated

> Category: Fintech/insurance deployment · Difficulty: very hard · Company: — · Status: interviewer-published · Sourcename: Khyati Thakur — LinkedIn FDE interview questions (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design AI claims triage for an insurer processing 30M claims under regulation. Architecture and controls?

## Solution

### Points

- Triage tiers: auto-approve low-risk/simple, assist adjusters on medium, human-only complex/contested; thresholds by value/risk.
- Controls: decision audit trail, explainability for denials, bias testing across protected groups, regulator reporting.
- Scale: batch + streaming ingestion, document understanding pipeline, cost per claim budget, peak (catastrophe) surge plan.
- Evals: historical adjudicated claims, overturn/appeal rate as ground truth, drift monitoring.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is scale + regulation + auditability together.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical: 30M claims/yr ≈ 82k/day. If 40% auto-triaged saving 15 min each at ₹600/hr loaded → ~₹49L/day gross saving — sensitivity is auto-rate at fixed overturn rate, which is why thresholds are conservative.

## Diagram

```text
30M claims: batch + streaming ingestion
                        |
                        v
Document understanding pipeline (cost/claim budget)
                        |
                        v
Triage by value/risk thresholds
   +--------------+---------------+---------------+
   v              v               v
Auto-approve   Adjuster-assist  Human-only
low-risk       medium           complex/contested
   +--------------+---------------+---------------+
                        |
                        v
Audit trail; explainable denials; bias testing by group
appeal/overturn rate = ground truth; surge plan for peaks
```

## Deep dive — derivations, edge cases and decision rules

At 30M claims a year (~82,000/day), triage is a queueing and expected-loss problem wearing a machine-learning costume. Each claim routed to a human costs handling time and delay; each auto-decided claim carries a probability of being wrong times the severity of that error — leakage on overpayment, regulatory and reputational cost on wrongful denial, which are not symmetric and must not share one threshold. Auto-approve a segment only while

$$P(\text{wrong} \mid \text{segment}) \times E[\text{severity}] \;<\; C_{manual} + C_{delay}$$

and set denial thresholds far stricter than approval thresholds, because an unexplained automated denial is precisely what insurance regulation targets: adverse decisions need reasons a claimant and an examiner can inspect, bias testing across protected groups, and a complete audit trail reconstructing which model, data, and policy version decided each claim. Scale cuts both ways: 30M claims give superb statistical power to detect drift and disparate impact within days, but a 0.1% systematic error is 30,000 mishandled claimants and a headline. Peak load is the other trap — catastrophe events can multiply inflow several-fold for days, so the design needs surge behaviour (relax auto-approve thresholds for low-value claims, defer document enrichment, protect the human queue for complex cases) decided in advance, not improvised during a flood. Ground truth arrives late and biased: appeal overturns measure only errors claimants noticed and contested, so supplement with random audit sampling of auto-decisions, including approvals nobody complained about.

**Hypothetical sensitivity (illustrative numbers only).** Take one slice: 1.8M motor-glass claims/year averaging ₹9,500, manual handling a hypothetical ₹420/claim, automated processing ₹35, and average leakage of ₹3,800 when an auto-approval is wrong (inflated invoice paid). Pure economics permits a wrong rate up to $(420-35)/3{,}800 \approx 10.1\%$ before automation stops paying — but that break-even is a trap, because fairness, fraud adaptation, and examiner expectations bind far earlier: cap the slice at a 1.5% audited error rate and the economics still clear easily, saving roughly $1.8\text{M} \times (385 - 0.015 \times 3{,}800) \approx 1.8\text{M} \times ₹328 \approx ₹59$ crore/year on this slice alone. Fraudsters adapt to any published threshold, so if wrong-rate drifts from 1.5% to 4% as garages learn the limit, leakage triples while the dashboard still shows "savings" — hence random audits: sampling 3,000 auto-approvals/month estimates a 1% error rate to about ±0.36 points (standard error $\sqrt{0.01 \times 0.99/3000} \approx 0.18\%$), enough to catch a doubling within a month.

Edge cases interviewers probe: "Model is accurate overall but denies one region at twice the rate" — segment-level fairness metrics and less-discriminatory-alternative searches are launch gates, not post-hoc reports. "Documents are photos of handwritten bills" — document-understanding confidence must feed triage; low extraction confidence routes to humans regardless of claim value. "Regulator asks why claim #X was denied" — you must replay the exact inputs, model version, and reason codes, or the programme pauses. "Catastrophe surge triples volume" — pre-agreed surge thresholds and overtime triggers, with denial automation suspended first. "Adjusters rubber-stamp the assist tier" — measure override rates; near-zero overrides mean you have automation without accountability, so insert blind second reviews on a sample.

Decision rules: if a segment's audited error rate exceeds its cap (say 1.5% for low-value approvals, near-zero tolerance for automated denials), tighten thresholds automatically and notify compliance. If override rates in the assist tier fall under 2%, treat it as unsupervised automation and re-impose review sampling. If extraction confidence on any required field is under 0.9, route to a human even for small claims. If inflow exceeds 2× the daily norm, invoke the surge playbook and freeze threshold changes until volume normalises. If a protected-group outcome gap exceeds the pre-registered tolerance on monthly testing, halt expansion of auto-decisions pending a documented remediation plan.

### Sources

- NAIC, Model Bulletin: Use of Artificial Intelligence Systems by Insurers: https://content.naic.org/sites/default/files/national_meeting/Materials-Att-3-2023-11-22-Model-Bulletin-NM-Draft_%20Clean.pdf
- Regulation (EU) 2024/1689 (AI Act), Official Journal: https://eur-lex.europa.eu/eli/reg/2024/1689/oj

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

scale + regulation + auditability together

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Controls: decision audit trail, explainability for denials, bias testing across protected groups, regulator reporting. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Scale: batch + streaming ingestion, document understanding pipeline, cost per claim budget, peak (catastrophe) surge plan. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around scale + regulation + auditability together: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Triage tiers: auto-approve low-risk/simple, assist adjusters on medium, human-only complex/contested; thresholds by value/risk. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where scale + regulation + auditability together needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Insurer with 30M claims, regulated”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is scale + regulation + auditability together. I would start by triage tiers: auto-approve low-risk/simple, assist adjusters on medium, human-only complex/contested; thresholds by value/risk. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

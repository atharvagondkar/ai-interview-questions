---
title: Hospital patient and resource tracker
group: Forward Deployed Engineering
order: 119
---
# Hospital patient and resource tracker

> Category: Decomposition · Difficulty: hard · Company: Palantir · Status: single report · Sourcename: TechPrep — Palantir decomposition round guide

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design a hospital patient-record and resource-tracking system (beds, staff, equipment).

## Solution

### Points

- Users/decisions: bed management, staffing, transfers; metric: wait time, occupancy, safety incidents.
- Data: ADT events, bed state, staff roster, equipment location; integration via HL7/FHIR where available.
- MVP: live bed board + predicted discharges; alerts for bottlenecks; downtime procedure.
- Privacy/compliance: role access, audit, minimum necessary data per view.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is real-time operational picture with clinical safety.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
ADT events --+  Bed state --+  Staff roster --+  Equipment --+
             |              |                 |              |
             v              v                 v              v
        Integration layer (HL7/FHIR where available)
                        |
                        v
Live bed board + predicted discharges
                        |
                        v
Alerts: bottlenecks for bed mgmt, staffing, transfers
                        |
                        v
Role-based views (minimum necessary data) + audit
downtime procedure when feeds fail
```

## Deep dive — derivations, edge cases and decision rules

A hospital tracker is a queueing system wearing a dashboard's clothes. Beds, staff, and equipment constrain flow, and Little's Law ties the pieces together: average occupancy $L$ equals arrival rate $\lambda$ multiplied by average length of stay $W$, so $L=\lambda W$. This identity is unforgiving. If admissions rise or discharge slows, occupancy must rise unless capacity grows; no visualisation changes that. Variability is the hidden enemy. As utilisation $\rho=\lambda/(c\mu)$ approaches 1 for $c$ beds with service rate $\mu$, waiting time grows roughly in proportion to $1/(1-\rho)$, which is why a ward at 95% occupancy feels catastrophically worse than one at 85% despite only ten points of difference:

$$W_q \approx \frac{\rho}{1-\rho}\cdot\frac{c_a^2+c_s^2}{2}\cdot\frac{1}{c\mu}$$

This Kingman-style approximation shows the three levers: lower utilisation, reduce arrival variability $c_a$ by smoothing elective admissions, or reduce service variability $c_s$ by standardising discharge steps. Predicted discharges therefore matter more than a prettier bed board. Model each patient's discharge probability by hour using diagnosis group, pending tests, transport, and pharmacy status, then aggregate into expected free beds with intervals. ADT events — admit, discharge, transfer — are the authoritative state changes; bed state, roster, and equipment location join onto that spine. Where HL7 or FHIR feeds exist, consume them; where they do not, design manual entry with the same event semantics so the model does not fork.

Safety and privacy shape every view. A bed manager needs location and readiness, not full clinical notes; minimum-necessary access, role-based views, and audit trails are functional requirements, and downtime procedure is part of the design, not an appendix.

**Second worked example (hypothetical).** Suppose, hypothetically, a 620-bed hospital admits 155 patients daily with average stay $W=3.6$ days. Little's Law gives $L=155\times3.6=558$ occupied beds, or 90% occupancy. If discharge-before-noon improvements cut stay by 0.3 days, occupancy falls to $155\times3.3=511.5$, freeing about 46 beds without construction. Now cost the programme hypothetically at ₹40,00,000 yearly for discharge coordinators and tooling. If each freed bed-day contributes ₹9,000 in avoided boarding and elective throughput, break-even needs $4{,}000{,}000/9{,}000\approx444$ bed-days yearly, only about 1.2 beds freed on average — far below the 46-bed effect. Sensitivity: if admissions simultaneously rise 8% to 167 daily, occupancy returns to $167\times3.3\approx551$, so the gain becomes avoided crisis rather than empty beds; state which benefit you are claiming before leadership banks both.

**Edge cases and probes.** A bed marked free but not cleaned, staffed, or equipped is not capacity; model bed states as occupied, vacated, cleaning, ready, and blocked, with timestamps. Isolation requirements, gender-specific wards, and ICU step-down constraints mean aggregate occupancy hides binding sub-queues — report by ward and care level. Equipment tracking fails when devices are hoarded; show last-seen location and staleness rather than asserting availability. Interviewers may probe feed failure: freeze the board with a visible as-of time, fall back to manual census, and reconcile on recovery without double-counting transfers. If predicted discharge is wrong for a patient, the system must never pressure clinicians; it forecasts beds, it does not order discharges.

**Decision rules.** If ward occupancy exceeds 92% for four consecutive hours, then trigger escalation: expedite ready discharges, open surge capacity, and review elective admissions. If ADT feed lag exceeds 15 minutes, then banner every view as stale and switch decisions to manual census. If predicted discharges by noon fall below expected admissions by more than 10 beds, then alert bed management before the emergency department boards patients. If a role's view contains data not needed for its decisions, then remove those fields regardless of convenience. If equipment location data is older than one shift, then label it unknown instead of available.

### Sources

- [HL7 FHIR R5 — Overview](https://hl7.org/fhir/R5/overview.html)
- [HHS — HIPAA Minimum Necessary FAQs](https://www.hhs.gov/hipaa/for-professionals/faq/minimum-necessary/index.html)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

real-time operational picture with clinical safety

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Data: ADT events, bed state, staff roster, equipment location; integration via HL7/FHIR where available. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: MVP: live bed board + predicted discharges; alerts for bottlenecks; downtime procedure. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around real-time operational picture with clinical safety: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Users/decisions: bed management, staffing, transfers; metric: wait time, occupancy, safety incidents. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where real-time operational picture with clinical safety needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Hospital patient and resource tracker”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is real-time operational picture with clinical safety. I would start by users/decisions: bed management, staffing, transfers; metric: wait time, occupancy, safety incidents. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

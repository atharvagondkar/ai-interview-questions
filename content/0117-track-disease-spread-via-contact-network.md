---
title: Track disease spread via contact network
group: Forward Deployed Engineering
order: 117
---
# Track disease spread via contact network

> Category: Decomposition · Difficulty: hard · Company: Palantir · Status: single report · Sourcename: TechPrep — Palantir decomposition round guide

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design a system to track how a disease spreads through a contact network for a health authority.

## Solution

### Points

- Clarify: decision (tracing priority, isolation, resource allocation), data sources, legal basis.
- Graph model: persons, contacts (time, duration, setting), test results; risk scoring per contact.
- Privacy: pseudonymisation, role-based access, retention limits, aggregate public reporting.
- Reality: missing contacts, reporting lag; present risk ranks with uncertainty, not false precision.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is graph data with privacy and incomplete reporting.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Case reports + contact data (legal basis checked)
                        |
                        v
Graph: persons -- contacts (time, duration, setting)
       test results attached to person nodes
                        |
                        v
Risk score per contact (exposure-weighted)
                        |
                        v
Tracing priority / isolation / resource decisions
                        |
                        v
Privacy: pseudonymisation, role-based access,
retention limits, aggregate-only public reporting
Missing contacts + lag shown as uncertainty, not precision
```

## Deep dive — derivations, edge cases and decision rules

Model transmission as a time-respecting graph, not a static social network. An edge only matters if the contact occurred while the index case was infectious, with duration, proximity, setting, and ventilation modifying the per-contact hazard. If $\beta$ is the transmission probability per minute in a given setting, the chance of infection over $d$ minutes is $1-(1-\beta)^d$, which saturates rather than growing linearly — the tenth minute adds less risk than the first. Combine multiple exposures from different cases by multiplying survival probabilities:

$$P(\text{infected})=1-\prod_{k=1}^{K}\left(1-p_k\right),\qquad p_k=1-(1-\beta_k)^{d_k}\,w(t_k)$$

where $w(t_k)$ weights infectiousness by time since symptom onset or exposure. This gives tracers a defensible priority rank: high $P$, recent exposure still inside the intervention window, and high onward-contact degree first. It also exposes uncertainty honestly. Missing contacts and reporting lag mean observed degree is a lower bound, so present ranks with data-completeness flags rather than decimal-point false precision. Backward tracing deserves equal billing: finding a shared source event can reveal many cases at once, whereas forward tracing alone follows chains that may already have branched.

At population level, the effective reproduction number $R_t$ summarises whether each case replaces itself. If ascertainment is $\alpha$, observed cases understate true infections by roughly $1/\alpha$, and any dashboard that ignores $\alpha$ will mislead resource allocation toward well-tested groups.

**Second worked example (hypothetical).** Suppose, hypothetically, a health authority receives 180 confirmed cases daily and each names 9 contacts, yielding 1,620 contacts. Tracers can complete 700 quality follow-ups daily. Ranking by the exposure formula concentrates risk: assume the top 700 contacts carry 78% of expected secondary infections, while random ordering would cover $700/1620\approx43\%$. If expected secondary infections total 140, prioritisation covers about 109 versus 60 randomly — roughly 49 extra infections intercepted, hypothetically. Break-even for adding 10 tracers costing ₹25,000 daily in total: if each intercepted infection avoids ₹900 in testing, isolation support, and downstream tracing, the team must intercept at least $25{,}000/900\approx28$ extra infections daily to pay for itself. Sensitivity: if risk concentration is weaker and the top 700 carry only 55%, prioritisation gains shrink and hiring or better case interviews may beat algorithmic ranking.

**Edge cases and probes.** Superspreading settings break average-based planning; the system must surface venue-linked clusters, not only person-to-person chains. Asymptomatic and pre-symptomatic spread means symptom onset is a noisy anchor for $w(t)$, so widen windows and show the assumption. Duplicate identities across labs and clinics can split one person into three nodes; probabilistic record linkage with manual review for merges is essential. Interviewers may probe privacy: pseudonymised identifiers, role-based access, retention limits tied to the incubation period, and aggregate public reporting with small-cell suppression. If legal basis is absent for a data source, the correct design excludes it, however useful it would be.

**Decision rules.** If a contact's exposure was more than one incubation period ago and they remain asymptomatic with a negative test, then deprioritise them below recent high-risk contacts. If daily contacts exceed tracer capacity by more than 1.5 times for three consecutive days, then switch explicitly to risk-ranked triage and tell leadership what coverage is being dropped. If a venue links 5 or more cases within one incubation window, then trigger backward investigation of that setting. If ascertainment differs by more than twofold between districts, then normalise comparisons before reallocating resources. If a data field has no defined retention period and owner, then do not ingest it.

### Sources

- [WHO — Contact tracing for responders](<https://www.who.int/news-room/questions-and-answers/item/coronavirus-disease-(covid-19)-contact-tracing-for-responders>)
- [WHO — Guideline on contact tracing](https://www.who.int/news/item/26-05-2025-who-guideline-on-contact-tracing-now-available-in-arabic--chinese--french--russian-and-spanish)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

graph data with privacy and incomplete reporting

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Clarify: decision (tracing priority, isolation, resource allocation), data sources, legal basis. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to graph data with privacy and incomplete reporting; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Graph model: persons, contacts (time, duration, setting), test results; risk scoring per contact. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Privacy: pseudonymisation, role-based access, retention limits, aggregate public reporting. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where graph data with privacy and incomplete reporting needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Track disease spread via contact network”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is graph data with privacy and incomplete reporting. I would start by clarify: decision (tracing priority, isolation, resource allocation), data sources, legal basis. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

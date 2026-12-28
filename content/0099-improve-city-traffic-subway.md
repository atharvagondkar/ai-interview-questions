---
title: Improve city traffic / subway
group: Forward Deployed Engineering
order: 99
---
# Improve city traffic / subway

> Category: Decomposition · Difficulty: hard · Company: Palantir · Status: unverified claim · Sourcename: Open-FDE — FDE interview question bank

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A city wants to improve subway service / decide new lines using transit data. Decompose the problem and propose a first system.

## Solution

### Points

- Clarify decision owner and objective: crowding, reliability, coverage equity, revenue — each implies different system.
- Data: tap-in/out, train telemetry, schedules, census, complaints; gaps: no tap-out data, informal transit invisible.
- MVP: crowding/reliability dashboard per line-hour + simulation of headway changes before capital decisions.
- Stakeholders: operators, city politics, equity constraints — present trade-offs, not one 'optimal' answer.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is guide-attributed prompt: scope to a decision, not 'fix transit'.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Decision owner + objective first:
crowding | reliability | coverage equity | revenue
                        |
                        v
Data: tap-in/out, train telemetry, schedules,
census, complaints (gaps: no tap-out, informal transit)
                        |
                        v
MVP: crowding/reliability dashboard per line-hour
                        |
                        v
Simulate headway changes before capital decisions
                        |
                        v
Present trade-offs to operators/city, not one optimum
```

## Deep dive — derivations, edge cases and decision rules

If trains run at headway $h$ seconds and each carries $C$ passengers at an acceptable load, line capacity per direction is:

$$\text{Capacity} = \frac{3600\,C}{h}\ \text{passengers/hour}$$
 The binding constraint is usually the busiest station's dwell time: dwell grows with boarding volume, which lengthens headway, which accumulates more waiting passengers, which lengthens dwell further — the bunching instability. Formally, if passengers arrive at rate $\lambda$ per second at a station and each boarding adds $b$ seconds of dwell, a train arriving $\Delta$ seconds late faces $\lambda\Delta$ extra boarders and departs roughly $b\lambda\Delta$ seconds later still, so delays amplify whenever the feedback gain approaches one. So data products should target dwell-time and headway-regularity measurement per station-hour, because holding a train briefly at a low-demand station to restore even spacing can raise effective capacity without buying a single train. Little's law, $L=\lambda W$, connects the quantities executives argue about: average passengers in the system $L$, arrival rate $\lambda$, and average time in system $W$. If ridership is fixed, cutting $W$ (wait plus ride) is the same as cutting crowding $L$; any proposal should state which term it moves. For new lines, the honest first system is an origin–destination estimate with stated error: tap-in-only data forces inference of destinations from the next tap-in or from surveys, and informal transit (minibuses, shared taxis) is invisible in smart-card data, so coverage-equity claims built only on card data systematically underserve exactly the riders equity analysis claims to protect.

**Hypothetical worked example (invented figures).** A line runs $h=240$ seconds ($15$ trains/hour) with $C=900$ passengers per train, giving capacity $13{,}500$/hour against peak demand of $12{,}800$/hour — a load factor of $0.95$, where one cancelled train creates platform crowding that cascades. Option 1, signalling upgrade cutting headway to $180$ seconds: capacity rises to $18{,}000$/hour. Option 2, platform screen doors and level boarding cutting dwell variance so the existing $240$-second headway is actually held: suppose this recovers $8\%$ of effective capacity lost to bunching, to about $14{,}580$/hour. Now cost-effectiveness: assume (hypothetically) the signalling upgrade costs $\$180$M capital and the dwell programme $\$25$M. Passengers benefiting: $12{,}800$ per peak hour, $3$ peak hours/day, $250$ weekdays $=9.6$M passenger-trips/year. If signalling saves an average of $2.5$ minutes per trip and dwell work saves $1.2$ minutes, annual time saved is $400{,}000$ versus $192{,}000$ hours. At a value of time of $\$12$/hour, that is $\$4.8$M/year versus $\$2.3$M/year. Simple payback: $37.5$ years versus $10.9$ years. Break-even value of time at which signalling's extra $208{,}000$ hours/year justifies its extra $\$155$M over a $30$-year life is $155\text{M}/(30\times208{,}000)\approx\$24.84$/hour — so unless the city values passenger time above roughly $\$25$/hour, or credits signalling with reliability and capacity-growth benefits beyond time, the dwell programme wins first. Sensitivity: if peak demand grows $3\%$ annually, demand hits the dwell option's $14{,}580$ ceiling in about $4.4$ years, which flips the sequencing argument toward signalling despite worse payback.

Probes: "The mayor wants a new line to a politically favoured suburb — what do you show?" A trade-off table (riders served, cost per new rider, equity distribution) for that corridor versus alternatives, not a single optimum that launders a political choice into a technical one. "Your model says cut off-peak service; unions and night-shift workers object." Present load factors by hour alongside who rides then; efficiency and equity are different objectives and the decision owner must pick weights. "Tap-out data doesn't exist." Say which questions are therefore unanswerable precisely, and price the instrumentation (gates, sensors, surveys) as part of the proposal.

Decision rules: if peak load factor exceeds $0.9$ on the critical link, then prioritise headway regularity and dwell reduction before network expansion, because instability, not raw capacity, is binding; if a proposed line's cost per forecast daily rider exceeds twice the network average, then require an explicit equity or development justification rather than a ridership case; if destination inference error exceeds about $15\%$ on validation surveys, then do not publish station-level crowding rankings, only line-hour aggregates; if an intervention's break-even value of time is above the city's published appraisal value, then sequence the cheaper operational fix first and revisit with measured results.

### Sources

- General Transit Feed Specification, GTFS Schedule Reference: https://old.gtfs.org/schedule/reference/
- U.S. Bureau of Transportation Statistics, National Transit Map: https://www.bts.gov/national-transit-map

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

guide-attributed prompt: scope to a decision, not 'fix transit'

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: MVP: crowding/reliability dashboard per line-hour + simulation of headway changes before capital decisions. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around guide-attributed prompt: scope to a decision, not 'fix transit': propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Clarify decision owner and objective: crowding, reliability, coverage equity, revenue — each implies different system. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to guide-attributed prompt: scope to a decision, not 'fix transit'; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where guide-attributed prompt: scope to a decision, not 'fix transit' needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Improve city traffic / subway”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is guide-attributed prompt: scope to a decision, not 'fix transit'. I would start by clarify decision owner and objective: crowding, reliability, coverage equity, revenue — each implies different system. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

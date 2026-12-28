---
title: Taxi-trip data product for drivers
group: Forward Deployed Engineering
order: 98
---
# Taxi-trip data product for drivers

> Category: Decomposition · Difficulty: medium · Company: Palantir · Status: single report · Sourcename: Open-FDE — FDE interview question bank

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design a product using historical taxi-trip data to help drivers earn more.

## Solution

### Points

- User decision: where/when to position for next fare; metric = earnings per hour, deadhead miles.
- Data: trip records (pickup/dropoff, time, fare), weather, events; biases: only completed trips, driver behaviour confounds demand.
- MVP: heatmap of expected demand/value by zone-hour with confidence; simple aggregates before ML.
- Feedback loop: did following advice help? A/B by driver cohort; watch for herding (everyone to same hotspot).

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is decision support drivers trust, from messy trip data.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Historical trips: pickup/dropoff, time, fare
+ weather + events (bias: completed trips only)
                        |
                        v
Aggregate expected demand/value by zone-hour
(simple aggregates before ML; show confidence)
                        |
                        v
Driver view: heatmap -- where/when to position next
                        |
                        v
Outcome measured: earnings per hour, deadhead miles
                        |
                        v
A/B by driver cohort; watch herding to one hotspot
```

## Deep dive — derivations, edge cases and decision rules

The driver's real question is not "where is demand highest?" but "where is my expected earnings rate highest, net of driving there empty?" For zone $z$ in a given hour, model passenger arrivals as a Poisson process with rate $\lambda_z$ per hour and $n_z$ idle drivers competing, so a given driver's pickup rate is roughly $\lambda_z/n_z$ and expected wait is $n_z/\lambda_z$ hours. With mean fare $F_z$, deadhead distance $d_z$ at cost $c$ per mile, and mean trip duration $T_z$, the value rate of repositioning to $z$ is:

$$V_z = \frac{F_z - c\,d_z}{\,n_z/\lambda_z + T_z\,}$$

This one expression disciplines the whole product. A downtown hotspot can have the largest $\lambda_z$ yet mediocre $V_z$ because $n_z$ is large and trips are short and congested; an airport queue can win despite a long wait because $F_z$ is large. It also exposes the feedback loop: publishing $V_z$ raises $n_z$ in the top zone, which lowers $V_z$ until zones equalise — the herding equilibrium. A responsible product therefore recommends a distribution (or personalises by current location, which naturally spreads drivers via differing $d_z$) rather than broadcasting one pin to everyone. Estimation is the other half. Zone-hour cells are sparse: a cell with $3$ observed pickups last Tuesday is mostly noise. Empirical-Bayes shrinkage pulls each cell toward its parent average (zone across hours, hour across zones) with weight proportional to observed count, $\hat{\lambda} = (k + \alpha)/(t + \alpha/\lambda_0)$ for a Gamma prior, so the heatmap shows confidence-weighted value instead of lottery cells. Finally, historical trips record completed pickups, not unmet demand: a zone with no taxis shows zero trips even if passengers waited and gave up, so $\lambda_z$ estimated naively is censored by past supply.

**Hypothetical worked example (invented figures).** A driver finishing a drop-off at 18:00 chooses between staying in Zone A and deadheading $4$ miles to Zone B. Zone A: $\lambda_A=30$/hour, $n_A=15$ idle drivers, mean fare $\$14$, trip $25$ minutes. Expected wait $=15/30=0.5$ hour, so $V_A = 14/(0.5+0.417) \approx \$15.27$/hour. Zone B: $\lambda_B=48$/hour, $n_B=12$, fare $\$19$, trip $30$ minutes, deadhead $4$ miles at $\$0.70$/mile $=\$2.80$ and $12$ minutes. Expected wait $=12/48=0.25$ hour; cycle time $=0.2+0.25+0.5=0.95$ hour; $V_B=(19-2.80)/0.95\approx\$17.05$/hour. Repositioning wins. Break-even: solving $(19-2.80)/(0.7+n_B/48)=15.27$ gives $n_B\approx17.3$, so if more than about $17$ idle drivers are already heading to B, staying put is better — the precise threshold the product should compute live rather than showing a static "hot" colour. Sensitivity: if B's fare were $\$16$ instead of $\$19$, $V_B$ falls to about $\$13.89$/hour and the advice flips.

Probes to expect: "Drivers don't trust your numbers — now what?" Show the ingredients (expected wait, typical fare) and track realised versus predicted earnings per driver, publishing calibration, not just accuracy. "A concert ends in 20 minutes; history says this zone is dead." Blend scheduled-event signals as a multiplier on $\lambda_z$ with explicit uncertainty, and decay it after doors close. "Isn't this just surge pricing by another name?" No — the driver keeps the fare; you are allocating supply, but say plainly who captures value if a platform later monetises placement. "Rain doubles demand everywhere." Relative ranking may barely move; the honest output is "stay where you are," which a demand-only heatmap would never say.

Decision rules: if $V_z$ for the best alternative exceeds staying by less than $10\%$, then advise staying, because estimation error swamps the gain; if a zone-hour cell has fewer than roughly $30$ observed pickups in the training window, then shrink hard toward the parent average and label confidence low; if predicted idle drivers in a zone exceed the break-even $n_z$ derived above, then stop recommending it to additional drivers; if realised earnings for advised drivers do not beat a randomised holdout cohort over four weeks, then roll back the recommendation layer and keep only the descriptive heatmap.

### Sources

- NYC Taxi and Limousine Commission, TLC Trip Record Data: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
- NYC Taxi and Limousine Commission, TLC Trip Records User Guide: https://www.nyc.gov/assets/tlc/downloads/pdf/trip_record_user_guide.pdf

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

decision support drivers trust, from messy trip data

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Data: trip records (pickup/dropoff, time, fare), weather, events; biases: only completed trips, driver behaviour confounds demand. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: MVP: heatmap of expected demand/value by zone-hour with confidence; simple aggregates before ML. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around decision support drivers trust, from messy trip data: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: User decision: where/when to position for next fare; metric = earnings per hour, deadhead miles. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where decision support drivers trust, from messy trip data needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Taxi-trip data product for drivers”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is decision support drivers trust, from messy trip data. I would start by user decision: where/when to position for next fare; metric = earnings per hour, deadhead miles. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

---
title: Infection-spread grid simulation
group: Forward Deployed Engineering
order: 102
---
# Infection-spread grid simulation

> Category: Decomposition · Difficulty: hard · Company: OpenAI (FDE) · Status: single report · Sourcename: OpenAI FDE reports (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Model how an infection spreads through a population grid and where interventions help most. Design data model and simulation.

## Solution

### Points

- Clarify decision: intervention placement (testing, vaccination, closures) and objective (peak load vs total cases vs equity).
- Model: agent-based vs compartmental (SEIR) per cell; mobility between cells; parameter uncertainty ranges.
- Data: population density, mobility, case reports with lag/undercount; calibrate and validate against held-out periods.
- Output: scenario comparison with uncertainty bands — never a single predicted number.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is simulation assumptions stated, sensitivity over precision.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Decision first: testing | vaccination | closures
objective: peak load vs total cases vs equity
                        |
                        v
Grid cells: population density + mobility between cells
                        |
                        v
Model: SEIR compartments per cell, or agent-based
parameters carried as uncertainty ranges
                        |
                        v
Calibrate on case reports (lag + undercount corrected)
validate on held-out periods
                        |
                        v
Scenario comparison with uncertainty bands, never one number
```

## Deep dive — derivations, edge cases and decision rules

Start from the compartmental core before adding grid complexity. In an SEIR model with population $N$, transmission rate $\beta$, latent rate $\sigma$ (inverse incubation period) and recovery rate $\gamma$ (inverse infectious period):

$$\frac{dS}{dt}=-\beta\frac{SI}{N},\quad \frac{dE}{dt}=\beta\frac{SI}{N}-\sigma E,\quad \frac{dI}{dt}=\sigma E-\gamma I,\quad \frac{dR}{dt}=\gamma I$$

The basic reproduction number is $R_0=\beta/\gamma$ under homogeneous mixing: each infectious person generates $\beta$ effective contacts per unit time for an average of $1/\gamma$ time units. Two consequences interviewers expect you to derive rather than recite. First, the herd-immunity threshold: transmission cannot grow once the susceptible fraction falls below $1/R_0$, so the immune fraction needed is $1-1/R_0$ — and with vaccine efficacy $e$ against infection, required coverage is $(1-1/R_0)/e$, which can exceed $100\%$ for high $R_0$ and imperfect vaccines, a result worth stating plainly. Second, the final-size relation: the epidemic ends with susceptibles remaining, not exhausted, because growth stops when $S/N$ crosses $1/R_0$. On a grid, each cell $i$ has its own compartments and mobility coupling $M_{ij}$, the fraction of cell $i$ residents' contacts occurring in cell $j$; the force of infection in cell $i$ becomes $\beta\sum_j M_{ij} I_j/N_j$, and the system-wide threshold is governed by the dominant eigenvalue (spectral radius) of the next-generation matrix built from $\beta$, $\gamma$ and $M$. That is the rigorous version of "intervene in the hub cell": cells whose removal most reduces the spectral radius — high population, high outbound mobility — buy disproportionate control. Calibration must confront undercounting and lag: reported cases are a delayed, thinned sample of infections, so fitting $\beta$ directly to report dates biases timing; nowcasting the delay distribution and fitting to hospitalisations as a second, less-thinned signal are standard defences. Agent-based models earn their cost only when heterogeneity (households, schools, superspreading venues) changes the decision, not as a default.

**Hypothetical worked example (invented figures).** A city of $900{,}000$ in $9$ cells faces a pathogen with $R_0=2.6$ and a vaccine with efficacy $e=0.75$ against infection. Herd threshold: $1-1/2.6=61.5\%$ immune; required coverage $=0.615/0.75=82.1\%$, i.e. about $739{,}000$ people. Suppose supply covers only $450{,}000$ doses ($50\%$). Uniform allocation gives effective immune fraction $0.5\times0.75=37.5\%$, leaving $R_{\text{eff}}=2.6\times0.625=1.625$ — still growing. Concentrating doses in the three highest-mobility cells (hypothetically $40\%$ of population, $70\%$ of inter-cell contacts) cannot be scored by the scalar formula; the simulation's job is to compare spectral-radius reduction per dose. Break-even framing for a testing intervention instead: assume a test-and-isolate programme costing $\$1.8$M per month removes infectious person-days enough to cut $\beta$ by $18\%$, taking $R_{\text{eff}}$ from $1.625$ to $1.33$. If each averted infection saves $\$950$ in treatment and lost output (hypothetical) and the programme averts $2{,}400$ infections over the month, benefit is $\$2.28$M against $\$1.8$M cost. Break-even infections averted $=1.8\text{M}/950\approx1{,}895$; if sensitivity analysis with $R_0$ at the low end of its range ($2.2$) averts only $1{,}500$, the programme fails break-even and the honest recommendation flips to targeted vaccination. Presenting that flip point is worth more than a point forecast.

Probes: "Your model predicted $10{,}000$ cases; we saw $6{,}000$. Were you wrong?" Distinguish scenario projections conditional on behaviour from forecasts; behaviour changed partly because of the projection. "Why not just fit a curve to cases?" Because the decision is about interventions that change $\beta$ and $M$; a curve fit has no lever to pull. "One cell reports zero cases." Zero reports with weak testing is missing data, not absence; model ascertainment per cell or the map rewards not looking. "Can you tell us the peak date?" Give a distribution over peak timing across parameter samples, and say which decisions are robust across it.

Decision rules: if $R_{\text{eff}}$ under an intervention stays above $1$ across the plausible parameter range, then sell it as peak-delaying and load-reducing, never as suppression; if required coverage $(1-1/R_0)/e$ exceeds achievable uptake, then combine vaccination with transmission reduction rather than promising elimination; if mobility data are older than the current behaviour regime (school holidays, restrictions), then re-estimate $M$ or widen uncertainty bands until they cover the discrepancy; if two interventions rank differently on peak hospital load versus total cases, then present both rankings and make the decision owner choose the objective explicitly.

### Sources

- Kermack and McKendrick (1927), A Contribution to the Mathematical Theory of Epidemics: https://www.stat.cmu.edu/~kass/covid/KermackMcKendrick1927.pdf
- Delamater et al., Complexity of the Basic Reproduction Number (R0), Emerging Infectious Diseases (CDC): https://wwwnc.cdc.gov/eid/article/25/1/17-1901_article?ref=arandomvariable.com

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

simulation assumptions stated, sensitivity over precision

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around simulation assumptions stated, sensitivity over precision: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Clarify decision: intervention placement (testing, vaccination, closures) and objective (peak load vs total cases vs equity). Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to simulation assumptions stated, sensitivity over precision; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Model: agent-based vs compartmental (SEIR) per cell; mobility between cells; parameter uncertainty ranges. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Data: population density, mobility, case reports with lag/undercount; calibrate and validate against held-out periods. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where simulation assumptions stated, sensitivity over precision needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Infection-spread grid simulation”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is simulation assumptions stated, sensitivity over precision. I would start by clarify decision: intervention placement (testing, vaccination, closures) and objective (peak load vs total cases vs equity). I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

---
title: Query a dataset without exposing raw data
group: Forward Deployed Engineering
order: 100
---
# Query a dataset without exposing raw data

> Category: Decomposition / privacy · Difficulty: hard · Company: Palantir · Status: unverified claim · Sourcename: Open-FDE — FDE interview question bank

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Analysts need insights from a sensitive dataset but must never see raw records. Design the query product.

## Solution

### Points

- Access model: approved query templates/aggregations, minimum cohort sizes, no row-level export.
- Privacy: differential privacy noise or k-anonymity thresholds, query auditing, differencing-attack detection.
- Utility: precomputed cubes for common questions, guided query builder, result caching with policy checks.
- Governance: data owner approves query classes; every query logged with requester and purpose.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is aggregate-only access with privacy guarantees.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Sensitive dataset (raw records never exposed)
                        |
                        v
Approved query templates / aggregations only
minimum cohort sizes; no row-level export
                        |
                        v
Privacy layer: differential-privacy noise or
k-anonymity thresholds; differencing-attack detection
                        |
                        v
Precomputed cubes + guided query builder
result cache checked against policy
                        |
                        v
Every query audited: requester + purpose; owner approves
```

## Deep dive — derivations, edge cases and decision rules

The core mechanism worth deriving is the Laplace mechanism for differential privacy. A counting query $f$ has sensitivity $\Delta=1$: adding or removing one person's record changes the count by at most one. Releasing $f(D)+\eta$ where $\eta$ is drawn from a Laplace distribution with scale $\Delta/\varepsilon$ gives $\varepsilon$-differential privacy:

$$\tilde{f} = f(D) + \text{Laplace}(\Delta/\varepsilon),\quad \text{SD} = \sqrt{2}\,\Delta/\varepsilon$$

That is, meaning the output distribution shifts by a factor of at most $e^{\varepsilon}$ when any single individual is included or excluded. The noise standard deviation is $\sqrt{2}\Delta/\varepsilon$, independent of dataset size — which is the whole point, and also the whole problem: absolute error is fixed, so relative error explodes for small cohorts. Composition is the second derivation candidates must own. Answering $k$ queries each at $\varepsilon_i$ costs, under basic composition, $\varepsilon_{\text{total}}=\sum_i \varepsilon_i$; privacy is a budget that depletes, not a per-query setting you can reset. This is why differencing attacks work against naive thresholding alone: ask for the count of patients with condition X in a postcode, then the same count excluding one known person, and subtract. Minimum cohort sizes (k-anonymity-style suppression) blunt this but do not compose — two overlapping large cohorts can still isolate an individual — whereas a budgeted noise mechanism bounds total leakage across all queries, including ones the attacker designs adaptively. The product consequence is a privacy ledger per dataset (and arguably per analyst cohort), query templates with bounded sensitivity (counts and clamped sums, never free-form SQL with arbitrary predicates), and caching: re-asking an identical query must return the identical noisy answer, or averaging repeated answers cancels the noise.

**Hypothetical worked example (invented figures).** Suppose the data owner sets a quarterly budget $\varepsilon_{\text{total}}=1.0$ for a sensitive health dataset, and analysts typically run $20$ distinct counting queries per investigation. Equal allocation gives $\varepsilon_i=0.05$ per query, so noise SD $=\sqrt{2}/0.05\approx28.3$ on every count. For a cohort of $850$, that is a relative SD of $3.3\%$ — usable. For a rare-condition cohort of $60$, relative SD is $47\%$ — the answer is decoration. Break-even cohort size for a $5\%$ relative SD: $n^* = 28.3/0.05 \approx 566$. Below roughly $570$ people, at this budget and query volume, counting answers cannot meet a $5\%$ accuracy bar, so the product should refuse, coarsen the geography or time window until the cohort clears the bar, or spend more budget with owner approval. Sensitivity: if analysts can pre-register just $5$ queries instead of $20$, $\varepsilon_i$ rises to $0.2$, noise SD falls to about $7.1$, and the break-even cohort drops to roughly $141$ — a concrete argument for guided query templates over free exploration. Conversely, doubling the quarterly budget to $\varepsilon=2.0$ halves noise but weakens the guarantee to $e^2\approx7.4$ as the maximum likelihood-ratio shift, a governance decision the data owner, not the analyst, must sign.

Probes: "Why not just remove names and give us the rows?" Because quasi-identifiers (postcode, age band, admission date) re-identify people when joined with external data; de-identification by removal is not a guarantee. "The noise made our board number wrong." Report confidence intervals with every answer and precompute high-value aggregates once, spending budget deliberately, instead of letting ad-hoc queries burn it. "Two teams each got budget $\varepsilon=1$; are we at $\varepsilon=1$ or $2$?" Two, if both query the same underlying people — composition is over the dataset, not the org chart, which is why the ledger is centralised. "Can we query until the answer looks right?" That is adaptive querying against noise; identical-query caching plus budget accounting is the containment.

Decision rules: if expected cohort size is below the break-even $n^*$ for your accuracy bar at the allocated $\varepsilon_i$, then coarsen dimensions or refuse rather than returning noise dressed as insight; if a query's sensitivity cannot be bounded (unclamped sums, max/min, free-text predicates), then it does not ship as a template; if cumulative spend would exceed the dataset's budget for the period, then queries stop or escalate to the data owner — never silently reset; if a result will drive an irreversible decision, then spend budget on one pre-registered, high-$\varepsilon$ release instead of many exploratory ones.

### Sources

- NIST SP 800-188, De-Identifying Government Datasets: Techniques and Governance: https://www.nist.gov/publications/de-identifying-government-datasets-techniques-and-governance
- Dwork and Roth, The Algorithmic Foundations of Differential Privacy: https://doi.org/10.1561/0400000042

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

aggregate-only access with privacy guarantees

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Utility: precomputed cubes for common questions, guided query builder, result caching with policy checks. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around aggregate-only access with privacy guarantees: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Access model: approved query templates/aggregations, minimum cohort sizes, no row-level export. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to aggregate-only access with privacy guarantees; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Privacy: differential privacy noise or k-anonymity thresholds, query auditing, differencing-attack detection. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where aggregate-only access with privacy guarantees needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Query a dataset without exposing raw data”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is aggregate-only access with privacy guarantees. I would start by access model: approved query templates/aggregations, minimum cohort sizes, no row-level export. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

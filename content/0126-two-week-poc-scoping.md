---
title: Two-week POC scoping
group: Forward Deployed Engineering
order: 126
---
# Two-week POC scoping

> Category: Pilot design · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Customer wants a proof of concept in two weeks. Scope it so it proves value and doesn't become throwaway.

## Solution

### Points

- One workflow, real (sampled) data, real users; success metric agreed before building.
- Reuse production-shaped architecture at small scale; fake only what doesn't affect the proof.
- Daily demos, failure log, eval on customer cases from day three.
- Exit: production plan, gaps list, pricing/scope for phase two — POC without path is theatre.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is thin end-to-end slice on real data.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Two-week POC: one workflow, real sampled data, real users
success metric agreed before building starts
                        |
                        v
Production-shaped architecture at small scale
fake only what does not affect the proof
                        |
                        v
Daily demos + failure log
eval on customer cases from day three
                        |
                        v
Exit pack: production plan, gaps list,
phase-two scope and pricing
```

## Deep dive — derivations, edge cases and decision rules

**A two-week POC is an experiment with a sample-size budget.** The scarcest resource is not engineering days but observed real cases: if the workflow sees $v$ cases per day and data access lands on day $d$, the evaluation sample is at most $v \times (10-d)$ weekday cases, and the detectable effect shrinks only with $\sqrt{n}$. For a handling-time improvement with standard deviation $\sigma$, the standard error of the mean is $\sigma/\sqrt{n}$, so a POC that starts measuring on day eight cannot statistically resolve small wins no matter how good the demo looks. Scope follows from the riskiest assumption: list the assumptions that would kill phase two — data quality, user trust, integration access, unit economics — and spend the fortnight retiring the cheapest-to-test fatal one first, in the spirit of alpha prototyping. Capacity arithmetic disciplines the feature list too: two engineers for ten days is twenty engineer-days, minus demos, access delays and evaluation, leaving perhaps twelve build days; anything not on the critical path to the agreed metric is explicitly parked. Faking is legitimate only where it does not touch the assumption under test — a stubbed SSO is fine, stubbed data quality is fraud against your own experiment.

**Hypothetical sensitivity (invented numbers).** Suppose a claims-triage POC sees 260 real cases per day, data access arrives day three, and evaluation runs for the remaining seven weekdays: $n \approx 1{,}820$ cases. Baseline handling is 14 minutes per case; the POC measures 10.5 minutes, saving 3.5 minutes at a loaded ₹800 per hour, worth about ₹47 per case or $260 \times 47 \approx ₹12{,}200$ per day at full volume. Suppose phase two costs ₹2.6 million to productionise. Break-even is $2{,}600{,}000/12{,}200 \approx 213$ working days of full-volume saving — under a year, a defensible case. Sensitivity: if the true saving is only 1.5 minutes, daily value falls to roughly ₹5,200 and break-even stretches to about 500 working days, which should flip the recommendation to renegotiate scope or price. The POC report must therefore present the confidence interval on minutes saved, not just the point estimate, because the investment decision flips inside that interval.

**Probes interviewers add.** "The customer cherry-picked clean cases for you?" Answer: sample from the live queue by rule, log exclusions, and report performance on the excluded slice separately. "Data access slips to day seven?" Answer: pre-agree the fallback — synthetic or historical sampled data with a written caveat — and shrink claims accordingly rather than pretending the proof held. "Executives love the demo and want it in production Monday?" Answer: the exit pack already lists the gaps — auth, audit, error handling, support — with effort, so enthusiasm converts into a funded phase two instead of an unsupported launch. "POC users are your friendliest team?" Answer: include at least one sceptical or high-volume team, or adoption evidence is worthless.

Put the capacity constraint in the same units as the plan:

$$\text{build days} \approx 20 - \text{demo, access and evaluation days} \approx 12$$

so any feature estimated beyond that envelope is not descoped later, it is rejected on day one with the arithmetic shown to the sponsor.

**Decision rules.** If the success metric and its measurement method are not signed by day two, then stop building and escalate — an unmeasured POC is theatre. If by day five the riskiest assumption is still untested, then cut features until it is. If the lower confidence bound on value implies break-even beyond 18 months, then recommend against phase two at the quoted price. If any faked component touches the assumption under test, then the POC result is declared invalid and rerun or rescoped.

### Sources

- [GOV.UK Service Manual — How the alpha phase works](https://www.gov.uk/service-manual/agile-delivery/how-the-alpha-phase-works)
- [GOV.UK Service Manual — Making prototypes](https://www.gov.uk/service-manual/design/making-prototypes)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

thin end-to-end slice on real data

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Reuse production-shaped architecture at small scale; fake only what doesn't affect the proof. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Daily demos, failure log, eval on customer cases from day three. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around thin end-to-end slice on real data: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: One workflow, real (sampled) data, real users; success metric agreed before building. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where thin end-to-end slice on real data needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Two-week POC scoping”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is thin end-to-end slice on real data. I would start by one workflow, real (sampled) data, real users; success metric agreed before building. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

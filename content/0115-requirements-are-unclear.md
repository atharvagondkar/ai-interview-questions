---
title: Requirements are unclear
group: Forward Deployed Engineering
order: 115
---
# Requirements are unclear

> Category: Discovery · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Customer asks for 'an AI dashboard' with no clear requirements. Your first two weeks?

## Solution

### Points

- Shadow users, inventory decisions and current workarounds; find the expensive recurring decision.
- Prototype with real data fast to make requirements concrete; iterate in days.
- Scope wedge with success metric, data readiness check, stakeholder map, risks.
- Written one-pager: problem, wedge, out-of-scope, pilot criteria — signed by sponsor.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is discovery sprint ending in a scoped wedge.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
'We need an AI dashboard' (no requirements)
                        |
                        v
Shadow users; inventory decisions + current workarounds
find the expensive recurring decision
                        |
                        v
Prototype on real data fast; iterate in days
                        |
                        v
Scope wedge + success metric + data-readiness check
stakeholder map + risks
                        |
                        v
One-pager signed by sponsor: problem, wedge,
out-of-scope, pilot criteria
```

## Deep dive — derivations, edge cases and decision rules

“AI dashboard” is a solution-shaped request hiding an unknown decision. Your first job is to inventory recurring decisions and price their errors, because a dashboard only earns its keep when it changes an action earlier or more accurately than the current workaround. For each candidate decision $i$, estimate frequency $f_i$, cost of a wrong or late call $c_i$, current error rate $e_i$, and the fraction of error a feasible system could remove $r_i$. Rank by expected recoverable value, then penalise data unreadiness:

$$\text{Score}_i=\frac{f_i\,c_i\,e_i\,r_i}{1+\lambda D_i}$$

where $D_i$ counts missing owners, unjoined keys, stale feeds, or unlabelled outcomes, and $\lambda$ reflects how much integration pain you will tolerate in a two-week discovery. This derivation prevents two classic failures: building the most requested chart rather than the most expensive decision, and choosing a glamorous model whose labels do not exist. Shadow users to observe workarounds — spreadsheets, chat messages, phone calls — because those artefacts reveal the real fields, thresholds, and exceptions. Prototype on real, permissioned data within days, even as a static table with three filters, so stakeholders react to concrete rows instead of adjectives.

Value of information guides how long discovery should run. If a one-week prototype can distinguish between two wedges whose annual values differ by $\Delta V$, and the prototype costs $K$ in delayed delivery, it is worth building when the probability of changing the decision times $\Delta V$ exceeds $K$. That is the rigorous version of “iterate fast”: you are buying decision quality, not demonstrating speed.

**Second worked example (hypothetical).** Suppose, hypothetically, shadowing finds 240 stock-out decisions weekly. Each late decision costs ₹1,800 in expedited freight, the current error rate is 18%, and a simple risk ranking could remove one-third of those errors. Gross weekly value is $240\times1800\times0.18\times(1/3)=₹25{,}920$. A two-person discovery and prototype sprint costs ₹90,000 hypothetically. Break-even is $90{,}000/25{,}920\approx3.5$ weeks of operation after launch. Sensitivity: if the true error rate is only 6%, weekly value falls to ₹8,640 and break-even stretches to about 10.4 weeks; if frequency is 80 rather than 240, the wedge should be rejected unless another decision shares the same data pipeline. Presenting that sensitivity tells the sponsor exactly which assumption to validate first.

**Edge cases and probes.** If executives want a board-level view while operators need exception queues, build the operator wedge and derive the executive aggregate from it, not the reverse. If data owners cannot grant access in two weeks, prototype with synthetic or sampled data but label every conclusion provisional and make access the pilot gate. If users disagree on the definition of a metric, surface both definitions with row-level examples and force a named owner to choose. Interviewers may ask what you do on day one: answer with calendar-shaped specifics — stakeholder map, five shadowing sessions, decision inventory, data-readiness checks, and a day-10 readout. If the sponsor refuses to sign a one-pager, treat unsigned scope as a risk to price, not a detail to ignore.

**Decision rules.** If a candidate decision occurs less than weekly and costs little when wrong, then deprioritise it regardless of executive curiosity. If no labelled outcome or proxy exists for the top decision, then choose the next decision whose success can be measured within one pilot cycle. If the prototype does not change any user action in observed sessions, then stop polishing visuals and revisit the decision. If data freshness is slower than the decision window, then redesign around batch planning or fix the feed before modelling. If two wedges score within 20% of each other, then pick the one with the named owner and accessible data.

### Sources

- [The Scrum Guide](https://scrumguides.org/scrum-guide.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

discovery sprint ending in a scoped wedge

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around discovery sprint ending in a scoped wedge: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Shadow users, inventory decisions and current workarounds; find the expensive recurring decision. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to discovery sprint ending in a scoped wedge; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Prototype with real data fast to make requirements concrete; iterate in days. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where discovery sprint ending in a scoped wedge needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Requirements are unclear”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is discovery sprint ending in a scoped wedge. I would start by shadow users, inventory decisions and current workarounds; find the expensive recurring decision. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

---
title: Customer eng team feels threatened
group: Forward Deployed Engineering
order: 113
---
# Customer eng team feels threatened

> Category: Stakeholders · Difficulty: medium · Company: — · Status: interviewer-published · Sourcename: Khyati Thakur — LinkedIn FDE interview questions (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Customer's engineering team sees you as a threat and blocks access. How do you turn them into allies?

## Solution

### Points

- Understand fear: job security, blame for legacy, loss of control; never go around them to execs as first move.
- Co-design: architecture reviews together, their standards adopted, knowledge transfer explicit in plan.
- Credit publicly, share wins, leave them able to run it — your exit competence is their safety.
- Escalate only with evidence and sponsor alignment if blocking persists.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is make them co-owners, not bypassed.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Deep dive — derivations, edge cases and decision rules

Treat the blockage as a cooperation problem, not a personality defect. The customer engineers control three scarce assets you cannot buy with executive enthusiasm: production access, tacit knowledge of failure modes, and the credibility to tell operators that a new tool is safe. Their payoff is asymmetric. If your pilot succeeds, leadership may credit the vendor; if it corrupts a queue or exposes data, they own the incident and the cleanup. Model each access or review request as a repeated game in which their cooperation probability $p_t$ rises after kept promises and falls after surprises. A simple updating rule is $p_{t+1}=p_t+\alpha(\text{kept commitment})-\beta(\text{surprise})$, with $\beta>\alpha$ because one bypass can erase several routine wins. Expected delay is therefore not just calendar time; it is queueing behind reviewers who have no incentive to prioritise you:

$$E[T]=\frac{n_{\text{requests}}}{(1-\rho)\,\mu_{\text{review}}\,p_t}+T_{\text{rework}}$$

Here $\rho$ is reviewer utilisation, $\mu_{\text{review}}$ is reviews completed per week at full cooperation, and $T_{\text{rework}}$ grows when designs arrive without their standards, naming, observability, or rollback conventions. The derivation matters in the room: going over their heads may raise nominal priority for one ticket while lowering $p_t$ for every later ticket, so total $E[T]$ can worsen even though the first approval arrives sooner. Co-design attacks both terms — fewer, better-prepared requests reduce $n_{\text{requests}}$, and adopting their linting, identity, and deployment patterns cuts $T_{\text{rework}}$.

**Second worked example (hypothetical).** Suppose, hypothetically, 14 customer engineers support 6 access or design requests per week, a cooperative reviewer clears 2 per week, and utilisation is already $\rho=0.8$. At $p_t=0.35$, effective throughput is $(1-0.8)\times2\times0.35=0.14$ requests weekly per reviewer pool in this stylised model, so trust-building is the bottleneck, not coding speed. You propose pairing 4 hours weekly for three weeks (12 engineer-hours) to co-author the threat model, runbook, and acceptance tests. If that lifts $p_t$ to $0.7$, throughput doubles. Break-even: if each week of earlier pilot access avoids 9 hours of manual reconciliation, the 12-hour investment pays back after $12/9=1.33$ weeks of acceleration. If it accelerates launch by less than about 10 days, it does not pay on time alone, though it may still pay through lower incident risk — say that distinction aloud rather than inflating the claim.

**Edge cases and probes.** If they demand source-code escrow or forbid any vendor-held logs, answer with boundary design: customer-owned repositories, pinned artefacts, and audit exports they control. If one respected senior engineer is the blocker while juniors are curious, do not recruit juniors against her; ask her to define the failure she fears and make it a testable acceptance criterion. If the sponsor orders you to bypass them, ask what decision the sponsor will personally own when on-call is paged, and propose a joint session instead. If access is legally restricted, separate genuine compliance gates from discretionary delay by requesting the policy citation and the named approver. Interviewers may probe: “What if they still refuse after six weeks?” Answer with evidence, dates, options offered, and a sponsor decision — not with a complaint about attitude.

**Decision rules.** If a request waits more than 5 business days without a named reviewer, then shrink it, attach the exact diff or data sample, and ask for a 30-minute joint review. If two consecutive designs are rejected for standards you were never shown, then pause feature work and co-write the checklist before submitting a third. If $p_t$ proxies — review latency, meeting attendance, volunteered context — do not improve after three kept commitments, then escalate with a factual timeline and a proposed decision, not a character judgement. If they accept co-ownership of rollback and on-call, then give them veto power over production promotion; control traded for accountability is the alliance.

### Sources

- [Google SRE Book — Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/)
- [Google SRE Workbook — Postmortem Culture](https://sre.google/workbook/postmortem-culture/)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

make them co-owners, not bypassed

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Credit publicly, share wins, leave them able to run it — your exit competence is their safety. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around make them co-owners, not bypassed: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Understand fear: job security, blame for legacy, loss of control; never go around them to execs as first move. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to make them co-owners, not bypassed; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where make them co-owners, not bypassed needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Customer eng team feels threatened”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is make them co-owners, not bypassed. I would start by understand fear: job security, blame for legacy, loss of control; never go around them to execs as first move. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

---
title: Production incident at customer site
group: Forward Deployed Engineering
order: 127
---
# Production incident at customer site

> Category: Incident · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your deployed system is down/misbehaving at a customer during business hours. Run the incident.

## Solution

### Points

- Triage: impact scope, workaround/rollback, status cadence to customer stakeholders.
- Debug with traces/logs inside boundary; preserve evidence; involve product eng with reproduction.
- Postmortem joint with customer: timeline, root cause, prevention actions with owners/dates.
- Trust: proactive disclosure beats customer discovering it; credit for honesty compounds.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is restore service, communicate, then root-cause.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
System down/misbehaving at customer, business hours
                        |
                        v
Triage: impact scope --> workaround or rollback
status cadence to customer stakeholders
                        |
                        v
Debug with traces/logs inside boundary; preserve evidence
product eng engaged with a reproduction
                        |
                        v
Fix verified; service restored; disclosure proactive
                        |
                        v
Joint postmortem: timeline, root cause,
prevention actions with owners and dates
```

## Deep dive — derivations, edge cases and decision rules

**Run the incident on expected-loss arithmetic, not adrenaline.** User impact accumulates as rate times duration times affected fraction: with $r$ sessions per hour, fraction $a$ affected, and $t$ hours to mitigate, impacted sessions are $r \cdot a \cdot t$, which is why shaving detection and decision time usually beats shaving fix time. Total time to restore decomposes as

$$T_{\text{restore}} = T_{\text{detect}} + T_{\text{triage}} + T_{\text{mitigate}} + T_{\text{verify}}$$

and each term has a different owner and lever: alerting quality, a named incident commander with rollback authority, a rehearsed mitigation, and a verification check that proves recovery rather than assuming it. The rollback-versus-fix-forward choice is an expectation comparison: rollback has a known duration $T_r$ and known state; fix-forward has a distribution with a fat tail. Choose rollback when $T_r$ is below the expected fix time weighted by tail risk, especially while impact is still accumulating. Error-budget burn rate frames severity for the customer conversation: burning budget at 20 times the sustainable rate converts an abstract outage into "this consumes a month of reliability allowance in about a day and a half," which focuses stakeholders on mitigation over root-cause debate during business hours.

**Hypothetical sensitivity (invented numbers).** Suppose the customer sees 3,800 sessions per hour, 22% are affected, and each affected session costs ₹260 in lost conversion and support handling. Loss accrues at $3{,}800 \times 0.22 \times 260 \approx ₹217{,}000$ per hour, about ₹3,600 per minute. A rehearsed rollback takes 12 minutes, costing roughly ₹43,000 of additional impact. Fix-forward is estimated at 25 minutes with a 30% chance of stretching to 90 minutes: expected duration $0.7\times25 + 0.3\times90 = 44.5$ minutes, about ₹161,000 of expected impact. Break-even: fix-forward only wins if its expected duration falls below the 12-minute rollback, or if rollback itself carries a data-loss penalty exceeding roughly ₹118,000. Sensitivity: if the affected fraction is actually 5% rather than 22%, per-minute loss drops to about ₹820 and buying 30 minutes of diagnosis costs ₹25,000 — patience becomes affordable, which is why measuring $a$ accurately in the first minutes changes the right decision.

**Probes interviewers add.** "The system is up but giving wrong answers?" Answer: treat silent quality failure as an incident with the same command structure, freeze the suspect model or prompt version, and sample outputs against the golden set to bound the blast radius. "Bad writes already reached the customer's database?" Answer: containment includes identifying and quarantining affected records with the customer, not just restoring the service — restoration without data remediation is half an incident. "Logs contain personal data and cannot leave the boundary?" Answer: debug in-boundary, export only redacted traces and aggregates, and bring product engineering to the evidence rather than evidence to engineering. "The customer demands a root cause on the first call?" Answer: give impact, mitigation and next update time; label hypotheses as hypotheses, because a wrong confident cause destroys more trust than an honest timeline.

Communication cadence is part of mitigation, not decoration: a predictable update rhythm with impact, current action and next update time prevents stakeholder escalation from consuming the responders, and a single named voice avoids contradictory status reaching the customer's leadership.

**Decision rules.** If affected fraction exceeds 10% of sessions or loss exceeds ₹2,000 per minute, then declare a major incident and start 30-minute stakeholder updates immediately. If a rehearsed rollback exists and expected fix time exceeds rollback time, then roll back first and diagnose on the restored system. If impact cannot be measured within 15 minutes, then assume the worst credible scope until instrumentation proves otherwise. If the same failure recurs within 30 days, then prevention actions from the first postmortem are escalated as overdue commitments, not rewritten as new ones.

### Sources

- [Google SRE Book — Managing Incidents](https://sre.google/sre-book/managing-incidents/)
- [NIST — Computer Security Incident Handling Guide](https://www.nist.gov/publications/computer-security-incident-handling-guide)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

restore service, communicate, then root-cause

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Postmortem joint with customer: timeline, root cause, prevention actions with owners/dates. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around restore service, communicate, then root-cause: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Triage: impact scope, workaround/rollback, status cadence to customer stakeholders. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to restore service, communicate, then root-cause; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where restore service, communicate, then root-cause needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Production incident at customer site”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is restore service, communicate, then root-cause. I would start by triage: impact scope, workaround/rollback, status cadence to customer stakeholders. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

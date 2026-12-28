---
title: Handover, runbook, enablement
group: Forward Deployed Engineering
order: 128
---
# Handover, runbook, enablement

> Category: Handover · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You are leaving the account in a month. Make the customer self-sufficient.

## Solution

### Points

- Runbooks: deploy, rollback, eval gates, incident playbooks, common failure fixes.
- Training: operators, admins, their engineers (pairing, not slideware); recorded sessions + docs.
- Ownership map: who owns data, prompts, evals, costs after exit; escalation path to vendor support.
- Success check: customer ships a change + handles a drill incident without you.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is operability as a deliverable.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
FDPM leaves in one month
                        |
                        v
Runbooks: deploy, rollback, eval gates,
incident playbooks, common failure fixes
                        |
                        v
Training by pairing (operators, admins, their engineers)
recorded sessions + docs, not slideware
                        |
                        v
Ownership map: data | prompts | evals | costs
escalation path to vendor support
                        |
                        v
Proof: customer ships a change + handles a drill alone
```

## Deep dive — derivations, edge cases and decision rules

**Handover quality is coverage weighted by risk, not document count.** Enumerate the operational tasks the customer must perform alone — deploy, rollback, rotate credentials, rerun evals, handle the five likeliest incidents, explain a cost spike — and weight each by frequency $f_i$ and severity $s_i$. Readiness is the weighted fraction the customer has demonstrably performed unaided:

$$R = \frac{\sum_i f_i s_i \, \mathbb{1}[\text{performed unaided}]}{\sum_i f_i s_i}$$

A runbook nobody has executed contributes zero to the numerator, which is why drills, not documents, are the deliverable. Knowledge also decays: without practice, procedural recall falls off roughly exponentially, so a single training week followed by silence guarantees the first real incident becomes relearning under pressure. The countermeasure is spaced practice — short drills at increasing intervals — plus runbooks written as executable checklists with verification steps, so the artefact carries the memory the person cannot. Ownership mapping completes the derivation: every recurring decision (prompt changes, eval thresholds, model upgrades, spend approval) needs a named customer owner, because unowned decisions silently revert to the departed FDE's inbox or, worse, to nobody.

**Hypothetical sensitivity (invented numbers).** Suppose extending embedded support by one month costs ₹950,000, and a mishandled production incident in the first quarter after exit costs ₹2.4 million in downtime, emergency vendor help and executive escalation. If handover drills and pairing cut the probability of such an incident from 45% to 15%, expected saving is $(0.45-0.15)\times2{,}400{,}000 = ₹720{,}000$ — less than the extension cost, so on incident avoidance alone the extension does not pay. Break-even probability reduction is $950{,}000/2{,}400{,}000 \approx 39.6$ percentage points. Sensitivity: if incident cost is ₹4 million because the system now touches revenue workflows, break-even falls to about 23.8 points and the same 30-point reduction justifies extending. The honest conversation with the customer is therefore about their incident cost and current drill performance, not about how much documentation exists.

**Probes interviewers add.** "The customer's trained operator resigns a month after you leave?" Answer: train at least two people per critical task, record sessions, and keep runbooks executable by a competent newcomer — bus factor is a handover metric. "Service accounts and API keys are in your name?" Answer: transfer or rotate every credential into customer-owned vaults before exit and verify the system runs with your access revoked; a handover that breaks on revocation was never complete. "Prompts were tuned informally and nobody knows why?" Answer: prompt and threshold changes go through version control with eval results attached, starting now, so rationale survives departure. "Vendor support SLA does not match the customer's timezone or severity needs?" Answer: surface that gap in the ownership map with escalation paths tested by a real ticket before exit, not discovered during the first outage.

Enablement should also leave behind a decision log recording why thresholds, prompts and model versions were chosen and what evidence would change them, because the customer's first independent change is where undocumented rationale turns into either paralysis or reckless experimentation. Pair that with a 30-60-90 day check-in cadence that tapers, so early questions surface while context is fresh rather than accumulating into a support crisis.

**Decision rules.** If weighted readiness $R$ is below 0.85 two weeks before exit, then extend pairing on the uncovered high-severity tasks or formally transfer that risk in writing. If any critical task has exactly one trained customer operator, then handover is not complete until a second person passes the drill. If the customer has not shipped one change and handled one drill incident unaided, then exit slips or scope of support is renegotiated. If a runbook step cannot be verified by an observable check, then rewrite it before it counts toward readiness.

### Sources

- [Google SRE Workbook — On-Call](https://sre.google/workbook/on-call/)
- [Google SRE Workbook — Postmortem Culture](https://sre.google/workbook/postmortem-culture/)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

operability as a deliverable

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Ownership map: who owns data, prompts, evals, costs after exit; escalation path to vendor support. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around operability as a deliverable: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Runbooks: deploy, rollback, eval gates, incident playbooks, common failure fixes. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to operability as a deliverable; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Training: operators, admins, their engineers (pairing, not slideware); recorded sessions + docs. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where operability as a deliverable needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Handover, runbook, enablement”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is operability as a deliverable. I would start by runbooks: deploy, rollback, eval gates, incident playbooks, common failure fixes. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

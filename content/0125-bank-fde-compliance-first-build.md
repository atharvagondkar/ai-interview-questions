---
title: Bank FDE: compliance-first build
group: Forward Deployed Engineering
order: 125
---
# Bank FDE: compliance-first build

> Category: Fintech deployment · Difficulty: very hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Embedded at a bank building an AI assistant for relationship managers. First 90 days?

## Solution

### Points

- Map approvals: model risk, infosec, data governance, compliance/conduct; start paperwork week one.
- Wedge: internal knowledge assistant over approved docs; no customer advice generation in v1.
- Controls: PII handling, record retention, human accountability, audit, bias/quality evals on bank cases.
- Adoption: RM champions, workflow embedding (CRM), success = time saved + quality, not deflection.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is model risk, data and conduct approvals in parallel.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Bank, relationship-manager assistant, first 90 days
                        |
                        v
Week 1: map approvals -- model risk, infosec,
data governance, compliance/conduct; paperwork starts
                        |
                        v
Wedge: internal knowledge assistant over approved docs
no customer advice generation in v1
                        |
                        v
Controls: PII handling, retention, human accountability,
audit, bias/quality evals on bank cases
                        |
                        v
RM champions; embedded in CRM workflow; time saved + quality
```

## Deep dive — derivations, edge cases and decision rules

**Ninety days is a critical-path problem disguised as a building problem.** Model risk, infosec, data governance and conduct approvals each have lead times; run sequentially they sum, run in parallel the programme waits only for the longest chain plus integration points:

$$T_{\text{launch}} = \max_i\, T_i + T_{\text{integrate}} \quad\text{(parallel)} \qquad\text{vs}\qquad \sum_i T_i \quad\text{(sequential)}$$

That is why week one produces approval artefacts — intended-use statement, data inventory, control mapping — before features: every week an approval starts late moves launch a week, while a week of feature delay usually does not. Scope is the other lever, because approval depth scales with risk tier. Expected loss framing keeps the wedge honest: for a failure mode with probability $p$ per interaction, impact $I$, and $N$ interactions, expected loss is $p \cdot I \cdot N$, and controls are justified by how much they cut $p$ or $I$, not by how reassuring they sound. An internal knowledge assistant over approved documents keeps $I$ low — a wrong internal answer wastes RM time — whereas generated customer advice raises $I$ by orders of magnitude through conduct and suitability exposure, so it belongs in a later tier with its own validation, however eager stakeholders are.

**Hypothetical sensitivity (invented numbers).** Suppose 140 relationship managers each ask 9 questions per day, saving 7 minutes per answered question against searching policy documents, at a loaded ₹1,100 per hour. Full-adoption value is $140 \times 9 \times (7/60) \times 1{,}100 \approx ₹161{,}700$ per day. Suppose the programme — FDE time, platform, controls, training — costs ₹1.9 million per month, roughly ₹86,000 per working day. Break-even adoption is $86{,}000/161{,}700 \approx 53\%$ of RMs using it daily at that saving. Sensitivity: if real saving is 3 minutes rather than 7, full-adoption value drops to about ₹69,300 per day and break-even adoption exceeds 100%, meaning the wedge as scoped cannot pay — the correct response is to widen the document corpus or embed deeper in the CRM workflow to raise minutes saved, not to push adoption harder. Measuring minutes saved per query in the pilot is therefore a go/no-go input, not a vanity metric.

**Probes interviewers add.** "An RM pastes a client's full portfolio and asks what to recommend?" Answer: PII and advice-boundary detection routes this to a refusal-plus-safe-completion, logs the event for conduct review, and the assistant never crosses into personalised advice in v1. "The approved document was superseded yesterday?" Answer: corpus ingestion is versioned with effective dates, answers cite document version, and superseded sources are withdrawn from retrieval the same day. "The vendor swaps the underlying model?" Answer: that is a model change under the bank's validation policy, triggering re-evaluation on bank cases before production use — silent upgrades are contractually excluded. "Quality differs by client language or segment?" Answer: slice evals by language and segment from the start, because aggregate quality can hide exactly the disparity conduct teams will ask about.

Adoption mechanics belong in the control design too: champions in each RM team, answers embedded where RMs already work rather than in a separate portal, and feedback buttons whose submissions visibly change the corpus — because a compliant system nobody uses delivers neither value nor the usage evidence validators need for the next tier.

**Decision rules.** If any approval track has not started by end of week two, then launch date moves day-for-day and stakeholders hear it that week, not in week ten. If a use case generates customer-facing advice, then it exits the v1 tier automatically, whatever its revenue promise. If pilot adoption is below 35% of target RMs by day 60, then fix workflow embedding before adding features. If measured saving falls below 4 minutes per query, then re-scope the wedge or stop, per the break-even arithmetic.

### Sources

- [Federal Reserve SR 11-7 — Supervisory Guidance on Model Risk Management](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf)
- [FCA Consumer Duty](https://www.fca.org.uk/firms/consumer-duty)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

model risk, data and conduct approvals in parallel

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to model risk, data and conduct approvals in parallel; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Wedge: internal knowledge assistant over approved docs; no customer advice generation in v1. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Controls: PII handling, record retention, human accountability, audit, bias/quality evals on bank cases. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around model risk, data and conduct approvals in parallel: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where model risk, data and conduct approvals in parallel needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Bank FDE: compliance-first build”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is model risk, data and conduct approvals in parallel. I would start by map approvals: model risk, infosec, data governance, compliance/conduct; start paperwork week one. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

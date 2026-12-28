---
title: Go-live incident on site
group: Forward Deployed PM
order: 85
---
# Go-live incident on site

> Category: Incident / trust · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

On go-live morning the agent gives wrong answers to executives in the room. First hour, first day, first week?

## Solution

### Points

- First hour: pause/rollback the faulty path, honest status to sponsor, preserve logs/traces for analysis.
- First day: root cause (data, prompt, model, permissions), blast radius, affected users, remediation + eval added.
- First week: fix verified on golden set, staged re-enable, joint postmortem with customer, prevention actions owned.
- Never blame customer data in the room even if true; bring evidence and a plan.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is contain, communicate, root-cause — in that order.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Go-live: agent gives wrong answers to executives
                        |
        +---------------+---------------+
        v               v               v
 FIRST HOUR        FIRST DAY        FIRST WEEK
 pause/rollback    root cause:      fix verified on
 faulty path;      data/prompt/     golden set;
 honest status;    model/perms;     staged re-enable;
 preserve traces   blast radius     joint postmortem
        +---------------+---------------+
                        |
                        v
New eval case added so this failure cannot recur silently
```

## Deep dive — derivations, edge cases and decision rules

Trust after a public failure is a Bayesian update, and executives weight vivid, witnessed errors far above base rates. Before go-live they hold a prior that the system is competent, say $P(\text{reliable})=0.85$ based on demos and evals. A wrong answer in the room is evidence $E$; if a reliable system would produce that scene with probability $0.05$ and an unreliable one with probability $0.60$, the posterior collapses. The practical derivation: you cannot argue the posterior back up with statistics in the first hour, because the likelihood ratio is doing the damage. You change the evidence stream instead — containment first (pause the faulty path so no new vivid errors accumulate), then a credible causal account, then verified performance on the customer's own cases under observation. Each staged re-enable with clean results is new evidence with a favourable likelihood ratio; that is why a monitored pilot rebuilds trust faster than a longer apology or a bigger eval deck sent by email.

$$P(R \mid E) = \frac{P(E \mid R)\,P(R)}{P(E \mid R)\,P(R) + P(E \mid \neg R)\,P(\neg R)} = \frac{0.05 \times 0.85}{0.05 \times 0.85 + 0.60 \times 0.15} \approx 0.32$$

One witnessed failure can plausibly cut perceived reliability from $85\%$ to near $32\%$; plan communications for that magnitude, not for mild disappointment.

**Hypothetical sensitivity (invented numbers, distinct from the example above).** Suppose the agent would serve 3,000 executive and manager queries in week one, wrong-answer rate on the faulty slice is 8%, and each visible error costs an estimated ₹40,000 in rework, escalation, and credibility. Uncontained expected harm is $3{,}000 \times 0.08 \times 40{,}000 =$ ₹96 lakh. Pausing that slice and routing to human review costs ₹6 lakh in overtime and delay. Break-even: pausing pays if it prevents just $6{,}00{,}000/40{,}000=15$ visible errors, i.e. if the true error rate exceeds $15/3{,}000=0.5\%$ on that slice. Sensitivity: even at a 1% error rate, expected harm is ₹12 lakh, double the pause cost — so under any plausible rate above half a percent, containment dominates hoping the room was unlucky. State that arithmetic to the sponsor when they pressure you to keep it live.

Edge cases: the wrong answer may expose another customer's or department's data, which converts a quality incident into a security incident with notification duties — check permissions before anything else; executives may have acted on the answer already, so blast-radius work includes decisions taken, not just queries logged; logs may be incomplete because the failure sits in retrieval, so preserve prompts, retrieved chunks, model version, and tool calls immediately; the root cause may be the customer's stale document, which you surface privately with evidence and a joint fix, never as blame in the room; a rollback may break a workflow already dependent on the new path, so keep a degraded read-only mode ready.

Rehearse the executive replay before re-enabling: run the exact questions that failed, plus their nearest neighbours, in a sandbox with the sponsor watching, and show citations and refusal behaviour rather than only correct answers. Agree the re-enable criteria in that session — cohort size, observation window, error threshold, and who can halt again — so the decision is procedural rather than emotional. Afterwards, the joint postmortem should name systemic causes such as missing pre-launch adversarial testing with executive-style questions, assign owners and dates, and be shared with the operators who will live with the fixes.

Decision rules: if wrong answers touch permissions, money movement, or regulated advice, then pause the whole agent, not just the slice; if the faulty slice cannot be isolated within one hour, then default to human-in-the-loop for all executive-facing queries; if root cause is not identified within one day, then keep restrictions and publish daily updates rather than speculating; if the golden set cannot reproduce the failure, then do not re-enable until a failing case is added and passes; if two clean staged cohorts pass agreed thresholds, then expand, and only then discuss the original go-live date again.

### Sources

- [Google SRE Book: Managing Incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE Workbook: Incident Response](https://sre.google/workbook/incident-response/)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

contain, communicate, root-cause — in that order

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around contain, communicate, root-cause — in that order: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: First hour: pause/rollback the faulty path, honest status to sponsor, preserve logs/traces for analysis. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to contain, communicate, root-cause — in that order; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: First day: root cause (data, prompt, model, permissions), blast radius, affected users, remediation + eval added. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: First week: fix verified on golden set, staged re-enable, joint postmortem with customer, prevention actions owned. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove contain, communicate, root-cause — in that order and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Go-live incident on site”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is contain, communicate, root-cause — in that order. I would start by first hour: pause/rollback the faulty path, honest status to sponsor, preserve logs/traces for analysis. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

---
title: Data readiness assessment
group: Forward Deployed PM
order: 79
---
# Data readiness assessment

> Category: Deployment / data · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Before deployment, assess whether a customer's data can support the promised AI use case. What do you check?

## Solution

### Points

- Inventory: sources, owners, freshness, format, duplicates, access controls, retention/legal constraints.
- Quality sampling: pull 200 real records/docs, grade completeness/accuracy; test retrieval on their top questions.
- Gap plan: connectors, cleanup, metadata/ACL fixes with owners and dates — priced into timeline honestly.
- Go/no-go: if data cannot support the promise, rescope the use case before signing success criteria.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is most AI failures are data failures found too late.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Inventory sources: owner | freshness | format | duplicates
                   access controls | retention/legal limits
                        |
                        v
Sample ~200 real records/docs: completeness + accuracy
                        |
                        v
Test retrieval on customer's top questions
                        |
                        v
Gap plan: connectors, cleanup, metadata/ACL fixes
          owners + dates priced into the timeline
                        |
                 Data supports promise?
                   yes /          \ no
                      v            v
                 Proceed      Rescope use case first
```

## Deep dive — derivations, edge cases and decision rules

Data readiness is a ceiling problem: end-to-end answer quality cannot exceed the product of the probabilities that each stage — retrieval finds the right source, the source is current, permissions allow showing it, and the content actually answers the question — succeeds. If those stages are roughly independent with success rates $q_1,\dots,q_4$, then $Q \le \prod_i q_i$, so four stages at 90% each cap quality at about 66% no matter how strong the model is. This decomposition turns a vague "our data is messy" into an auditable budget: sample records to estimate each $q_i$, fix the smallest first because marginal gain per point is highest there, and refuse to sign success criteria above the measured ceiling. Freshness deserves its own term: if documents update at rate $\lambda$ and your index refreshes every $\Delta$ days, the fraction stale is roughly $1-e^{-\lambda\Delta}$, which for weekly-changing policies and a monthly sync is ruinous even with perfect retrieval.

$$Q \le \prod_{i=1}^{4} q_i, \qquad \Pr(\text{stale}) \approx 1-e^{-\lambda \Delta}$$

Sampling design matters as much as sample size: stratify the 200-record audit by source system, document age, and owner, because a convenience sample from the tidy SharePoint site will certify readiness that the legacy file share then destroys in production. Retrieval testing should use the customer's real top questions, phrased as users phrase them, and score whether the correct, current, permitted document appears in the top results — three separate failure labels, not one pass/fail.

**Hypothetical worked example (illustrative only).** Suppose an audit of 240 sampled documents finds 78% complete, 85% current, 92% with correct ACL metadata, and retrieval places the right document in the top three for 88% of test questions. The ceiling is $0.78 \times 0.85 \times 0.92 \times 0.88 \approx 54\%$ end-to-end success, far below the 80% the sales deck promised. Cleanup options: metadata/ACL repair costs a hypothetical ₹4 lakh and lifts $q_3$ to 98%; a completeness drive with document owners costs ₹9 lakh and lifts $q_1$ to 92%; daily sync costs ₹3 lakh and lifts currency to 97%. Combined ceiling becomes $0.92 \times 0.97 \times 0.98 \times 0.88 \approx 77\%$ for ₹16 lakh. Break-even: if each point of success on 25,000 monthly queries is worth ₹140 in avoided manual handling, one point is worth ₹35,000 a month, so the 23-point gain is worth about ₹8 lakh a month and pays back in roughly two months — cleanup is cheap relative to failure. Sensitivity: if query volume is only 4,000 a month, payback stretches past a year and rescoping to the cleanest source system wins instead.

Edge cases: data exists but legal retention or residency rules forbid the intended use — that is a hard zero on one $q_i$, discovered by asking counsel before engineering. Duplicates with conflicting versions make retrieval confidently wrong — deduplication with a canonical-version rule beats a bigger embedding model. Permissions are correct in the source but flattened during ingestion — test with a low-privilege user account, because ACL bugs are silent until they are a breach. The customer's best data is in people's heads or chat threads — then the honest scope is a capture workflow first, AI second.

Decision rules: if measured ceiling is more than 10 points below the promised success criteria, then rescope or reprice before signing, not after the pilot. If any single $q_i$ is below 70%, then that fix is on the critical path with a named customer-side owner and date. If ACL correctness cannot be verified by sampling, then launch read-only on a public subset only. If freshness half-life is shorter than your sync interval, then fund incremental sync before any model upgrade.

### Sources
- [Google — Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml)
- [NIST — AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

most AI failures are data failures found too late

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Inventory: sources, owners, freshness, format, duplicates, access controls, retention/legal constraints. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to most AI failures are data failures found too late; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Quality sampling: pull 200 real records/docs, grade completeness/accuracy; test retrieval on their top questions. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Gap plan: connectors, cleanup, metadata/ACL fixes with owners and dates — priced into timeline honestly. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove most AI failures are data failures found too late and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Data readiness assessment”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is most AI failures are data failures found too late. I would start by inventory: sources, owners, freshness, format, duplicates, access controls, retention/legal constraints. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

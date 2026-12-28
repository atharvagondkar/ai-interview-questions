---
title: Detecting RAG quality degradation at an account
group: Forward Deployed PM
order: 68
---
# Detecting RAG quality degradation at an account

> Category: Evals / RAG · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A customer's RAG assistant 'feels worse' this month. How do you detect, prove and fix degradation on their data?

## Solution

### Points

- Instrument: answer acceptance, regeneration, escalation, citation click-through, sampled human grading weekly.
- Golden set from their real questions; run on every index/model/prompt change; slice by department/doc type.
- Causes: stale/duplicated docs, permission changes, embedding/index migration, model version drift, query mix shift.
- Fix + prove: root cause, remediation, before/after eval report to customer; add regression gate so it cannot silently recur.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is account-level evals on their golden set, drift detection.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Signals: acceptance | regeneration | escalation
         citation clicks | weekly sampled human grades
                        |
                        v
Golden set (real questions, sliced by dept/doc type)
   run on every index/model/prompt change
                        |
                        v
Degradation confirmed? --no--> query-mix / perception check
        | yes
        v
Cause: stale or duplicate docs | permission change
       embedding/index migration | model drift | mix shift
                        |
                        v
Fix --> before/after eval report --> regression gate
```

## Deep dive — derivations, edge cases and decision rules

### Localise the failure inside the retrieval chain

A grounded answer requires several events to all occur: the right document is indexed and current ($p_i$), retrieval ranks it into context ($p_r$), the model uses it rather than its prior ($p_g$), and citations point at the supporting passage ($p_c$). End-to-end correctness is approximately

$$ P(\text{correct}) \approx p_i \cdot p_r \cdot p_g \cdot p_c $$

which is why "feels worse" is undiagnosable until each factor is measured separately on the account's golden set: recall at $k$ for retrieval, faithfulness grading for grounding, citation precision for $p_c$, and index freshness lag for $p_i$. Mix shift is the classic confounder — if users start asking harder questions, average quality falls with no system change — so stratify by department, document type and question class, and compare like-for-like slices across months. Sampling discipline matters too: to detect a drop from 84% to 76% correct with conventional power you need roughly

$$ n \approx \frac{(z_{1-\alpha/2} + z_{1-\beta})^2 \, [p_1(1-p_1) + p_2(1-p_2)]}{(p_1 - p_2)^2} \approx 390 $$

graded answers per period, far more than the thirty anecdotes a frustrated sponsor will bring. Automated graders can scale this, but calibrate them against human labels on this account's data and report agreement, or you replace one unverifiable claim with another.

### Hypothetical sensitivity: is the dip real, and is the fix worth it?

Hypothetical example, invented numbers: the account runs 4,200 questions per week. A graded sample of 450 answers shows correctness falling from 84% to 76%; the standard error of the difference is about $\sqrt{0.84 \cdot 0.16/450 + 0.76 \cdot 0.24/450} \approx 2.7$ points, so an 8-point drop is roughly three standard errors — real, not noise. Slice analysis shows recall at $k$ fell only in HR-policy questions after a document migration duplicated stale versions, cutting $p_i$ for that slice. Each incorrect answer generates an escalation costing \$18 in support time, and 22% of incorrect answers escalate, so weekly excess cost is $4{,}200 \times 0.08 \times 0.22 \times \$18 \approx \$1{,}331$. A deduplication and re-indexing fix quoted at \$6,500 breaks even in about five weeks; sensitivity: if escalation cost were \$6, break-even stretches to roughly fifteen weeks, which changes whether you fix now or bundle with the next index rebuild. That framing — detection statistics plus remediation payback — is what converts an argument about feelings into a funded work order.

### Probes interviewers use here

- "The customer insists it degraded; your metrics say flat." Check mix shift and the slices they inhabit; a flat average can hide a collapsed department, and their perception may be locally correct.
- "A model upgrade shipped mid-month." Demand version pinning per account and pre/post golden-set runs; silent provider drift must be detectable from your own logs, not the customer's complaints.
- "Citations look right but answers are wrong." Citation presence is not faithfulness; grade whether the cited passage entails the claim, since decorative citations destroy trust fastest.
- "Permissions changed and answers got vaguer." Correct behaviour may look like degradation; verify the assistant refuses or omits restricted content rather than leaking it, and explain that trade to the sponsor explicitly.

### Decision rules

- If a slice drops more than 5 points on at least 200 graded answers, then treat it as an incident with an owner and a customer-facing timeline, not a backlog item.
- If recall at $k$ is stable but faithfulness fell, then suspect prompt or model change before touching the index.
- If index freshness lag exceeds the customer's document-update cadence, then fix ingestion before any model tuning.
- If no regression gate exists, then no index, embedding or model change ships to this account until the golden set runs automatically on every change.

### Sources

- [Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Es et al., RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

account-level evals on their golden set, drift detection

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Causes: stale/duplicated docs, permission changes, embedding/index migration, model version drift, query mix shift. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around account-level evals on their golden set, drift detection: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Instrument: answer acceptance, regeneration, escalation, citation click-through, sampled human grading weekly. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to account-level evals on their golden set, drift detection; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove account-level evals on their golden set, drift detection and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Detecting RAG quality degradation at an account”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is account-level evals on their golden set, drift detection. I would start by instrument: answer acceptance, regeneration, escalation, citation click-through, sampled human grading weekly. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

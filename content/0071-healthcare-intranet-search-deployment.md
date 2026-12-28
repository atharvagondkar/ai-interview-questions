---
title: Healthcare intranet search deployment
group: Forward Deployed PM
order: 71
---
# Healthcare intranet search deployment

> Category: Deployment case · Difficulty: very hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Deploy AI search over a hospital network's intranet: connectors, permissions, 30-day adoption plan, refusal behaviour. (Practice scenario — not an official company case.)

## Solution

### Points

- Connectors phased: policies/protocols first (high value, low PHI risk), then wikis/tickets; clinical systems later with separate review.
- Permissions: ACLs mirrored from source, tested with negative cases (user must NOT find restricted docs); audit every query.
- Refusals: no patient-specific advice, no PHI in answers beyond requester's access, clear escalation to clinical resources.
- 30-day adoption: two pilot departments, champion nurses/admins, top-50 questions eval, weekly quality report to governance.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is permissions and clinical safety dominate the design.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Phase 1 connectors        Phase 2             Phase 3
policies/protocols  -->   wikis/tickets  -->  clinical systems
(low PHI risk)                              (separate review)
        |
        v
Index with source ACLs mirrored per document
        |
        v
Staff query --> permission filter --> AI search answer
        |              |
        |              +--> restricted doc: never surfaced
        v
Refuse: patient-specific advice / PHI beyond access
        |
        v
Audit every query; 2 pilot depts; top-50 eval; weekly report
```

## Deep dive — derivations, edge cases and decision rules

### Permission correctness is a probability you must bound

In a hospital intranet, the catastrophic failure is not a mediocre answer; it is surfacing a restricted document — an HR investigation, a peer-review file, patient-adjacent material — to staff without rights. If the per-query probability of an ACL leak is $\varepsilon$ and the network runs $Q$ queries per week, expected leaks per week are $Q\varepsilon$, and the chance of at least one leak is

$$ P(\text{at least one leak}) = 1 - (1-\varepsilon)^{Q} \approx 1 - e^{-Q\varepsilon} $$

At $Q = 30{,}000$ weekly queries, even $\varepsilon = 10^{-4}$ gives roughly a 95% chance of a leak each week. This drives three design choices. First, enforce permissions at retrieval time against mirrored source ACLs — filter before ranking and generation, never ask the model to politely omit restricted text it has already seen, because anything in context can leak through paraphrase. Second, negative testing needs scale: by the rule of three, 3,000 clean negative tests (users querying for documents they must not find) bound $\varepsilon$ only below about $10^{-3}$, so combine synthetic ACL-diff tests on every sync with sampled human review. Third, freshness of ACLs matters as much as freshness of content: a revoked permission that syncs nightly leaves a day-long window, so revocation latency belongs in the governance report beside answer quality.

### Hypothetical sensitivity: sequencing connectors by value per risk

Hypothetical example, invented numbers: policies and protocols search serves 6,500 staff queries per week, saves a measured 4 minutes per successful query against the old intranet, and succeeds 78% of the time, worth $6{,}500 \times 0.78 \times (4/60) \approx 338$ staff-hours weekly. Governance, connector maintenance and weekly quality review cost 25 hours weekly, so break-even success rate is $25 / (6{,}500 \times 4/60) \approx 5.8\%$ — the wedge pays back almost immediately, and the real risk is safety, not ROI. Contrast a clinical-notes connector: hypothetical saving is larger per query, but if it raises $\varepsilon$ from $10^{-5}$ to $10^{-4}$ across 30,000 queries, expected leaks rise from 0.3 to 3 per week, and a single confirmed PHI exposure can halt the whole programme. Sensitivity: halving query volume halves expected leaks but does not change the ordering — sequence connectors by value density divided by leak exposure, which puts policies first, wikis second, and anything patient-adjacent last behind separate clinical and privacy review. Present that ordering, with these numbers labelled as planning assumptions, to the governance board in week one.

### Probes interviewers use here

- "A nurse asks for dosing guidance for a specific patient." Refuse patient-specific advice, surface the approved protocol document if she has access, and escalate to clinical resources; intranet search must not drift into unvalidated clinical decision support.
- "Two protocol versions contradict each other." Rank by effective date and owning department, show version and date in every citation, and flag conflicts to document owners rather than silently synthesising an average.
- "A department wants its restricted folder indexed 'just for convenience'." Convenience indexing without mirrored ACLs is exactly how leaks happen; require the source ACL to be correct first, then index.
- "Audit asks who saw a sensitive policy." Query-level audit logs must answer this without exposing query content more broadly than necessary; agree retention and access rules for the logs themselves with privacy officers up front.

### Decision rules

- If a connector cannot mirror source ACLs and propagate revocations within one hour, then it does not join the index, regardless of demand.
- If negative ACL tests find even one leak in pre-launch testing, then launch pauses for that connector until the cause is fixed and the full negative suite re-runs clean.
- If a query is patient-specific, then the system refuses and escalates; no confidence score overrides this rule.
- If pilot departments do not reach the agreed top-50 question success bar by day 30, then expansion to further departments waits, even if usage numbers look enthusiastic.

### Sources

- [U.S. Department of Health and Human Services, HIPAA Security Rule guidance](https://www.hhs.gov/hipaa/for-professionals/security/index.html)
- [U.S. Food and Drug Administration, Clinical Decision Support Software guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

permissions and clinical safety dominate the design

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around permissions and clinical safety dominate the design: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Connectors phased: policies/protocols first (high value, low PHI risk), then wikis/tickets; clinical systems later with separate review. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to permissions and clinical safety dominate the design; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Permissions: ACLs mirrored from source, tested with negative cases (user must NOT find restricted docs); audit every query. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Refusals: no patient-specific advice, no PHI in answers beyond requester's access, clear escalation to clinical resources. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove permissions and clinical safety dominate the design and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Healthcare intranet search deployment”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is permissions and clinical safety dominate the design. I would start by connectors phased: policies/protocols first (high value, low PHI risk), then wikis/tickets; clinical systems later with separate review. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

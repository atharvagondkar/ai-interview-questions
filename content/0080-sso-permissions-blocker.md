---
title: SSO/permissions blocker
group: Forward Deployed PM
order: 80
---
# SSO/permissions blocker

> Category: Security / stakeholders · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

IT security blocks go-live over identity and permissions. Unblock without weakening security.

## Solution

### Points

- Bring architecture: SSO/SAML/OIDC, SCIM provisioning, ACL mirroring, data residency, retention, subprocessors — documented before asked.
- Offer deployment shapes: VPC/BYOC, regional hosting, customer-managed keys; know cost/timeline of each.
- Pilot with limited data scope while full review completes; never ask IT to waive controls for launch date.
- Turn security champion into reference: their sign-off sells the next account.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is security review is a design input, not an obstacle.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
IT security blocks go-live (identity/permissions)
                        |
                        v
Architecture pack: SSO/SAML/OIDC + SCIM provisioning
ACL mirroring | data residency | retention | subprocessors
                        |
                        v
Deployment shape options (cost/timeline stated for each)
   VPC/BYOC | regional hosting | customer-managed keys
                        |
                        v
Limited-data pilot runs while full review completes
                        |
                        v
Sign-off without waiving controls --> security champion
```

## Deep dive — derivations, edge cases and decision rules

Identity blockers decompose into three separable problems that are often argued as one: authentication (who are you — SAML or OIDC against the customer's IdP), provisioning (who should exist here — SCIM create/update/deactivate from the HR source of truth), and authorisation (what may this person see — ACLs mirrored from source systems and enforced at retrieval time, not just in the UI). The security reviewer's real fear is usually the third, because an AI layer that indexes everything into one vector store can silently flatten permissions that took years to encode. The correct architecture keeps the permission check in the retrieval path: every chunk carries its source ACL, and a query filters by the requesting user's group memberships before ranking, so the model never sees content the user could not open directly. Deprovisioning latency is the quantifiable risk: if a leaver's access persists for $d$ days and they could reach $N$ sensitive documents, exposure scales as $d \times N$, which is why SCIM deactivation within hours, plus short token lifetimes, is a stronger answer than any policy document.

$$\text{Exposure} \approx d_{\text{deprovision}} \times N_{\text{reachable docs}}, \qquad \Pr(\text{leak}) \approx 1-(1-\epsilon)^{q}$$

The second relation matters for retrieval filtering: if each of $q$ daily queries has even a small probability $\epsilon$ of surfacing one unauthorised chunk due to stale group membership, leak probability compounds quickly, so group-sync freshness and negative tests — querying as a restricted user and asserting forbidden documents never appear — belong in the launch checklist with results shared to IT.

**Hypothetical worked example (illustrative only).** Suppose go-live delay costs the customer a hypothetical ₹9 lakh a month in unrealised automation savings, and three shapes are on the table: standard multi-tenant with SAML/SCIM ready in 2 weeks, regional hosting in 6 weeks at ₹4 lakh extra a year, and customer VPC/BYOC in 14 weeks at ₹22 lakh extra a year plus their platform team's time. Choosing VPC over standard purely for comfort costs about $3 \times 9 = $ ₹27 lakh in delay plus ₹22 lakh a year, so it needs to avert an expected loss above roughly ₹49 lakh in year one to break even; if IT's concern is a specific regulated dataset, a hybrid — standard tenant for general content, VPC or exclusion for that dataset — usually dominates. Break-even framing also disciplines the limited-scope pilot: piloting on 15% of content that carries 40% of the value captures ₹3.6 lakh a month during review, so refusing any pilot until full sign-off has a measurable price IT can weigh against residual risk. Sensitivity: if delay cost were ₹25 lakh a month because of a regulatory deadline, even the VPC path's delay becomes the dominant term and parallel-tracking the review with weekly evidence drops is worth dedicated staffing.

Edge cases: the customer uses an IdP you do not support — offer SAML as the lingua franca and price the custom integration honestly rather than promising it free. Group memberships in the IdP do not match document ACLs in the source system — mirror source ACLs, do not invent a parallel permission model. IT demands customer-managed keys but has no key-management process — surface the operational burden, including what happens if they lose the key. A business sponsor pressures IT to waive review for a launch date — refuse to be the lever; instead propose the limited-data pilot that lets both sides keep their integrity.

Decision rules: if ACL mirroring cannot be demonstrated with negative tests, then do not index permissioned content at all, regardless of sponsor pressure. If deprovisioning latency exceeds 24 hours, then shorten session/token lifetime to compensate and tell IT the number. If review has no named owner or checklist after two weeks, then escalate jointly with the sponsor to get one, because an unbounded review is a silent no. If IT signs off, then ask what evidence would make them a reference, and deliver exactly that during the first quarter.

### Sources
- [OpenID Foundation — Specifications](https://openid.net/developers/specs/)
- [IETF RFC 7644 — SCIM Protocol](https://www.rfc-editor.org/info/rfc7644/)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

security review is a design input, not an obstacle

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to security review is a design input, not an obstacle; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Offer deployment shapes: VPC/BYOC, regional hosting, customer-managed keys; know cost/timeline of each. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Pilot with limited data scope while full review completes; never ask IT to waive controls for launch date. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around security review is a design input, not an obstacle: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove security review is a design input, not an obstacle and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “SSO/permissions blocker”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is security review is a design input, not an obstacle. I would start by bring architecture: SSO/SAML/OIDC, SCIM provisioning, ACL mirroring, data residency, retention, subprocessors — documented before asked. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

---
title: Deploy inside customer VPC
group: Forward Deployed Engineering
order: 120
---
# Deploy inside customer VPC

> Category: Cloud deployment · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Deploy your AI product inside a customer's VPC with no internet egress. Architecture and update strategy?

## Solution

### Points

- Packaging: container images + model weights via approved transfer, pinned versions, offline licence/activation.
- No-egress design: internal endpoints only, customer IdP, customer-managed keys, logs stay inside.
- Updates: staged releases with rollback, eval suite run inside boundary before promotion.
- Support without access: diagnostic bundles customer reviews before sending, runbooks, training.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is air-gap discipline: models, updates, telemetry.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Customer VPC, no internet egress
+------------------------------------------------------+
| Container images + model weights (approved transfer) |
| pinned versions; offline licence/activation          |
| Internal endpoints only; customer IdP;               |
| customer-managed keys; logs stay inside              |
| Eval suite runs in-boundary before promotion         |
+------------------------------------------------------+
Updates: staged releases with rollback
Support: customer-reviewed diagnostic bundles + runbooks
```

## Deep dive — derivations, edge cases and decision rules

No-egress deployment inverts the usual SaaS assumptions: identity, keys, logs, model artefacts, licence checks, and even error reporting must all resolve inside the customer's boundary. Start by enumerating every outbound call a normal build makes — package registries, model downloads, telemetry, crash reporting, time synchronisation, certificate revocation — because each one needs an internal substitute or an explicit removal. Artefacts arrive through an approved transfer channel as signed, pinned bundles: container images, model weights, configuration schemas, and an eval suite that runs in-boundary before promotion. Verify signatures and hashes on import, since the transfer path is now part of your supply chain.

Update risk can be modelled like any release. If a release has defect probability $q$ and blast radius $B$ measured in affected requests before detection, expected harm is $qB$, and staged rollout shrinks $B$ by exposing a small cohort first. Detection time inside an air gap depends on customer-visible dashboards and agreed diagnostic bundles, not your telemetry pipeline, so mean time to detect is a negotiated operational property:

$$E[\text{harm}]=q \times r_{\text{traffic}} \times T_{\text{detect}} \times f_{\text{exposed}}$$

where $f_{\text{exposed}}$ is the canary fraction. Halving the canary or halving detection time halves expected harm; that derivation justifies investing in in-boundary evals and customer-run health checks before arguing about release frequency. Rollback must be a first-class, rehearsed operation with the previous bundle retained locally, because you cannot re-download it during an incident. Capacity planning also changes: GPU or CPU quotas are the customer's, so load testing and graceful degradation under quota exhaustion belong in acceptance criteria.

**Second worked example (hypothetical).** Imagine, hypothetically, a model bundle of 38 GB transferred through a customer-approved channel throttled to 50 Mbps. Transfer time is $38\times8/0.05=6{,}080$ seconds, about 101 minutes, before verification and staging. If releases are weekly, that is manageable; if a security patch must land within 4 hours, transfer plus eval plus canary must fit the window with margin. Suppose delta updates shrink the bundle to 6 GB, cutting transfer to about 16 minutes, but building delta tooling costs 4 engineer-weeks hypothetically. Break-even: if each emergency release without deltas risks missing the patch window and incurring a ₹5,00,000 service credit, and emergencies occur twice yearly with 40% miss probability, expected yearly saving is $2\times0.4\times500{,}000=₹4{,}00{,}000$. Against a ₹6,00,000 build cost, payback is about 1.5 years — worthwhile only if the contract term and patch obligations actually span that long.

**Edge cases and probes.** Licence expiry inside an air gap must degrade gracefully with advance warnings, never brick a production clinical or financial workflow at midnight. Clock skew breaks token validation; specify the customer's time source and tolerance. If the customer forbids vendor access entirely, support runs on runbooks, reproducible diagnostic bundles they review before sending, and joint screen-share sessions they initiate. Interviewers may probe model quality drift without telemetry: scheduled in-boundary evals on customer-held golden sets, with aggregate scores exported only by customer action. If a dependency has a critical CVE, your patch path is a new signed bundle, so vulnerability scanning must happen before transfer, not after.

**Decision rules.** If any component attempts an unapproved outbound connection in testing, then block release until that call is removed or given an internal endpoint. If canary error rate exceeds the pre-agreed threshold for 15 minutes, then roll back automatically to the retained bundle without waiting for vendor approval. If bundle transfer plus verification exceeds half the patch window, then require delta updates or pre-staged artefacts. If eval scores inside the boundary fall below the ship bar on any critical slice, then do not promote, even if the same build passed in your cloud. If diagnostic data cannot leave, then agree the exact bundle contents and review owner before go-live, not during the first incident.

### Sources

- [AWS Documentation — Virtual private clouds for your EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-vpc.html)
- [Kubernetes Documentation — Security](https://kubernetes.io/docs/concepts/security/)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

air-gap discipline: models, updates, telemetry

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Updates: staged releases with rollback, eval suite run inside boundary before promotion. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around air-gap discipline: models, updates, telemetry: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Packaging: container images + model weights via approved transfer, pinned versions, offline licence/activation. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to air-gap discipline: models, updates, telemetry; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where air-gap discipline: models, updates, telemetry needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Deploy inside customer VPC”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is air-gap discipline: models, updates, telemetry. I would start by packaging: container images + model weights via approved transfer, pinned versions, offline licence/activation. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

---
title: Air-gapped / regulated deployment
group: Forward Deployed Engineering
order: 121
---
# Air-gapped / regulated deployment

> Category: Deployment · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Government customer, air-gapped environment. What changes vs your standard cloud deployment?

## Solution

### Points

- No managed APIs: self-hosted models, sizing GPU/CPU honestly, capability trade-offs stated.
- Supply chain: vetted images, SBOM, vulnerability scanning offline, media-based patch process.
- Personnel: clearance, on-site procedures, documentation depth for accreditation.
- Design for accreditation from day one: controls mapping, audit logs, data classification.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is everything you took for granted is gone.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Air-gapped government environment (no managed APIs)
                        |
                        v
Self-hosted models; GPU/CPU sizing stated honestly
capability trade-offs vs cloud version made explicit
                        |
                        v
Supply chain: vetted images, SBOM, offline vuln scanning
media-based patch process
                        |
                        v
Clearance + on-site procedures for personnel
                        |
                        v
Accreditation by design: controls mapping, audit logs,
data classification from day one
```

## Deep dive — derivations, edge cases and decision rules

**Sizing is a memory equation, not a GPU shopping list.** In an air gap you cannot burst to a managed endpoint, so concurrency is capped by resident memory: weights plus the key–value cache for every simultaneous sequence. For a decoder with $P$ parameters stored at $b_w$ bytes each, $L$ layers, KV width $d_{kv}$, context $S$ tokens, batch $B$, and KV stored at $b_{kv}$ bytes, the footprint is approximately

$$M \approx P b_w + 2 L d_{kv} S B b_{kv} + M_{\text{runtime}}$$

The factor 2 covers keys and values. This derivation changes the conversation: doubling context $S$ for long government documents halves safe batch $B$ on fixed hardware, so "support 128k context" and "serve 40 analysts at once" are competing claims on the same bytes. Quantising weights shrinks only the first term; quantising or paging the KV cache attacks the second. Patching has a similar arithmetic. If critical fixes arrive at rate $\lambda$ per month and media-based transfer plus accreditation takes $T$ months end to end, expected exposure is roughly $\lambda T$ unpatched criticals at any moment, which is why the transfer pipeline's latency — scanning, signing, two-person media handling, staged rollout — is a security control, not logistics. Every artefact crossing the gap should carry a hash and provenance attestation verified inside, because the gap removes the network path, not the supply-chain path.

**Hypothetical sensitivity (invented numbers, distinct from the example above).** Suppose 420 analyst queries per day, each saving 11 minutes against manual search, at a loaded analyst cost of ₹900 per hour. Value per query is $(11/60)\times 900 = ₹165$, so gross value is $420\times165 = ₹69{,}300$ per day. Suppose the second GPU node needed for peak concurrency amortises, with power and support, to ₹26,400 per day. Break-even volume is $26{,}400/165 = 160$ queries per day, comfortably below 420. Now stress it: if measured saving is only 4 minutes, value per query falls to ₹60 and break-even rises to $26{,}400/60 = 440$ queries per day — above actual demand, so the second node destroys value and a smaller model or queueing at peak wins. That single sensitivity, minutes saved per query, is what the pilot must measure before hardware is procured.

**Probes interviewers add.** "Certificates expire and there is no NTP or DNS — what breaks first?" Answer: internal PKI with long-lived certs, monitored expiry alarms at 90/30/7 days, and a trusted internal time source, because TLS, log correlation and licence checks all silently depend on clock sanity. "A USB patch medium is itself the attack vector?" Answer: write-once media, hash verification against a separately transmitted signed manifest, malware scanning on a sacrificial station, and no return media. "No telemetry leaves — how do you know it is degrading?" Answer: local dashboards, log rotation sized so disks cannot fill, and quality sampling reviewed on site; absence of egress must not mean absence of observability. "The accredited model is two generations behind — defend that." Answer with the exposure equation and a pre-accredited upgrade lane, not embarrassment.

Accreditation evidence should be generated by the system itself — signed build manifests, configuration baselines, audit-log exports in the assessor's format — because hand-assembled evidence packages drift from reality between assessment cycles and consume the cleared staff you can least spare. Treat every manual evidence step as a defect with an owner and a removal date.

**Decision rules.** If required $M$ at target $B$ and $S$ exceeds 85% of device memory, then cut context, quantise KV, or add hardware — never ship hoping batch stays low. If patch latency $T$ exceeds 30 days for criticals, then pre-accredit a fast lane for security-only changes before go-live. If break-even volume exceeds 70% of forecast demand, then start on one node with explicit queueing and revisit after measured savings. If any component needs outbound licence, DNS or telemetry calls, then it is disqualified until that dependency is removed or internally mirrored.

### Sources

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [SLSA specification v1.0](https://slsa.dev/spec/v1.0/)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

everything you took for granted is gone

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Personnel: clearance, on-site procedures, documentation depth for accreditation. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around everything you took for granted is gone: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: No managed APIs: self-hosted models, sizing GPU/CPU honestly, capability trade-offs stated. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to everything you took for granted is gone; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Supply chain: vetted images, SBOM, vulnerability scanning offline, media-based patch process. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where everything you took for granted is gone needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Air-gapped / regulated deployment”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is everything you took for granted is gone. I would start by no managed APIs: self-hosted models, sizing GPU/CPU honestly, capability trade-offs stated. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

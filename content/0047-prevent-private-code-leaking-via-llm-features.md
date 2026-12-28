---
title: Prevent private code leaking via LLM features
group: AI Engineering
order: 47
---
# Prevent private code leaking via LLM features

> Category: Security / privacy · Difficulty: very hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your AI coding assistant must never leak private code across tenants or into training. Design the controls.

## Solution

### Points

- Isolation: per-tenant context, no cross-tenant retrieval/cache sharing; prompt caches keyed by tenant.
- Retention: zero-retention inference contracts, no training on customer code by default, deletion propagation to indexes/logs.
- Exfiltration: output filtering for secrets, tool egress controls, audit logs, red-team with canary tokens in repos.
- Compliance evidence: SOC2-style controls, data-flow diagram customers' security teams can verify.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is tenant isolation, retention, and exfiltration paths.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Tenant code -> [Per-tenant context; caches keyed
                by tenant; no cross-tenant retrieval]
                        |
                        v
        Zero-retention inference; no training
        on customer code by default
                        |
                        v
        Output secret filtering + egress controls
                        |
        Deletion propagates to indexes/logs
        Audit logs; canary tokens red-team leakage
Evidence: data-flow diagram security teams can verify
```

## Deep dive — derivations, edge cases and decision rules

Leakage is a set of channels, and each needs its own control because closing one says nothing about the others. Channel one is context contamination: retrieval, caches or session state mixing tenants. A prompt cache keyed only by token prefix is a cross-tenant channel by construction — a cache hit reveals that some other tenant submitted the same prefix, and timing side channels can confirm guesses about private code token by token. Keys must therefore include tenant identity, and shared-prefix caching across tenants should be treated as a disclosure, not an optimisation. Channel two is retention: prompts in logs, traces, abuse-review queues and backups are copies of private code with their own access lists and lifetimes; zero-retention has to cover every store, and deletion must propagate to indexes and derived embeddings, which can partially reconstruct source text. Channel three is training: code in training data can be memorised and regurgitated, with extraction risk rising for duplicated, distinctive sequences — hence no training on customer code by default, deduplication and memorisation testing if training is ever opted into. Channel four is the model as exfiltration path: a malicious repository can contain prompt injection that instructs the assistant to emit another file's contents or encode secrets into a suggested commit, so tool egress and output filtering are security boundaries, not quality features. Detection maths: plant canary strings unique per tenant; if each audit probe has probability $q$ of surfacing a leak that exists, $n$ independent probes detect with probability $1-(1-q)^n$, which tells you how much red-teaming buys.

$$
P(\text{detect}) = 1-(1-q)^n, \qquad \text{cache key} = (\text{tenant},\ \text{prefix hash},\ \text{policy version})
$$

**Hypothetical sensitivity example.** Suppose, hypothetically, a canary-probe campaign where any single probe has $q=0.02$ chance of eliciting a planted canary if a leak path exists. With $n=50$ probes, detection probability is $1-0.98^{50}\approx0.64$; with $n=150$, $1-0.98^{150}\approx0.95$. The sensitivity is brutal at small $q$: halving $q$ to $0.01$ doubles the probes needed for the same confidence, so probe quality (targeting plausible channels) beats probe volume. Cache economics cut the other way: suppose cross-tenant prefix sharing would raise cache hit rate from 30% to 38% on, hypothetically, 10 million requests a month, saving meaningful compute — the crossover calculation still loses, because a single confirmed cross-tenant disclosure costs enterprise trust that dwarfs inference savings; this is a case where the decision rule is categorical, not marginal, and saying so explicitly is the senior answer. Within-tenant caching keeps most of the benefit anyway, since repeated prefixes usually come from the same codebase.

Probes: "Embeddings are just numbers, surely safe to retain?" — embedding inversion can recover substantial text, so embeddings inherit the source's classification. "The model provider says zero retention" — verify contractually and architecturally: which subprocessors, which logs, what abuse-monitoring exceptions, and can you route through your own VPC or dedicated deployment. "A user pastes a secret into chat" — secret scanning on input and output, with redaction before logging. "Support needs to debug a tenant's session" — break-glass access with approval, time bounds and audit, never standing access. "Fine-tune per tenant for quality?" — then the adapter itself becomes tenant data: isolation, deletion and extraction testing apply to the weights.

Decision rules: if a cache, index or session store is not keyed by tenant, then it does not ship. If retention cannot be enumerated store by store, then assume code persists there and fix the inventory first. If training on customer code is proposed, then it requires explicit opt-in plus memorisation and extraction testing. If tools can reach the network, then egress is allow-listed and outputs are scanned for secrets. If a canary ever surfaces across a tenant boundary, then treat it as a security incident with disclosure obligations, not a bug ticket.

### Sources

- [Extracting Training Data from Large Language Models](https://arxiv.org/abs/2012.07805)
- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/projects/top-10-for-large-language-model-applications)

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

tenant isolation, retention, and exfiltration paths

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Isolation: per-tenant context, no cross-tenant retrieval/cache sharing; prompt caches keyed by tenant. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to tenant isolation, retention, and exfiltration paths; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Retention: zero-retention inference contracts, no training on customer code by default, deletion propagation to indexes/logs. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Exfiltration: output filtering for secrets, tool egress controls, audit logs, red-team with canary tokens in repos. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on tenant isolation, retention, and exfiltration paths.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Prevent private code leaking via LLM features”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is tenant isolation, retention, and exfiltration paths. I would start by isolation: per-tenant context, no cross-tenant retrieval/cache sharing; prompt caches keyed by tenant. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

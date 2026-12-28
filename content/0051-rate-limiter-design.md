---
title: Rate limiter design
group: AI Engineering
order: 51
---
# Rate limiter design

> Category: System design / coding · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design a rate limiter for an LLM API: per-tenant token and request limits, fairness, burst handling.

## Solution

### Points

- Limits on both requests/min and tokens/min (input+output), per tenant and per model; token bucket or sliding window.
- Distributed: Redis-backed counters with Lua atomicity, or local buckets with periodic sync accepting approximation — state trade-off.
- Fairness: weighted fair queuing under contention, priority tiers, 429 with Retry-After and limit headers.
- Abuse: burst caps, concurrent-request limits (long generations hold slots), cost-based limiting for expensive models.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is token-bucket with distributed state.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Tenant request -> [Rate limiter]
   limits: requests/min AND tokens/min (in+out)
   per tenant, per model; token bucket / sliding window
        |
   +----+----+
   v         v
Allowed   429 + Retry-After + limit headers
        |
Distributed: Redis counters, Lua atomicity, or local
  buckets + periodic sync (approximation, stated)
Fairness: weighted fair queuing, priority tiers,
  burst caps, concurrent-request limits
```

## Deep dive — derivations, edge cases and decision rules

A token bucket is defined by capacity $B$ (burst size) and refill rate $r$ (sustained rate). Tokens at time $t$ evolve as

$$T(t) = \min(B,\; T(t_0) + r(t - t_0) - \text{consumed})$$

and a request costing $c$ is admitted iff $T \geq c$. Two consequences candidates often miss. First, the bucket bounds admissions over any window $\Delta t$ by $B + r\Delta t$, so it permits a burst of $B$ instantly but the long-run average cannot exceed $r$; choosing $B$ is choosing how much instantaneous load downstream must absorb. Second, for LLM APIs the cost $c$ is not 1: input tokens are known at admission, output tokens are not, so you reserve against an estimate (prompt tokens plus requested max output, or a percentile of historical output for that tenant/endpoint) and settle the difference on completion — reserve-and-settle. Without reservation, a tenant can launch many long generations that each look cheap at admission and collectively blow the tokens-per-minute budget; without settlement refunds, honest tenants are charged for output they never received. Concurrency is a separate dimension: by Little's law, $L = \lambda W$, so at arrival rate $\lambda$ and mean generation time $W$, in-flight requests $L$ is what actually occupies GPU slots; a tenant sending few but very long requests can starve others while staying under RPM/TPM, hence a concurrent-request cap. Distributed enforcement trades accuracy for latency: a central Redis Lua script is atomic and exact but adds a network hop and a hot key per tenant; local buckets with periodic sync admit up to roughly $N \times B$ burst across $N$ gateways before sync, so either divide $B$ and $r$ by $N$ (conservative, wastes quota when gateways are unevenly loaded) or accept bounded over-admission and state the bound.

**Hypothetical worked example.** Tenant limit: 60 requests/min and 100k tokens/min, bucket $B = 100$k tokens, $r = 100\text{k}/60 \approx 1{,}667$ tokens/s. A burst of 20 requests each reserving 8k tokens (4k prompt + 4k max output) needs 160k tokens: the first 12 are admitted ($96$k), the rest get 429 with Retry-After $= (8{,}000 - 4{,}000)/1{,}667 \approx 2.4$ s for the next slot, computed from the deficit divided by $r$ — always derive Retry-After this way rather than returning a fixed value. If those 12 actually generate only 500 output tokens each, settlement refunds $12 \times 3{,}500 = 42$k tokens, immediately admitting ~5 more requests; without settlement the tenant is throttled for a full minute despite using 54k real tokens. Sensitivity on reservation percentile: reserving at max_tokens is safe but wasteful when typical output is 10% of max; reserving at the tenant's p90 output admits more concurrency but risks over-admission when many requests exceed p90 simultaneously — the crossover is where expected over-admission cost (GPU queueing delay for others) exceeds idle-quota cost, typically reserving p90–p99 for shared tiers and max for hard contractual caps. Fairness under contention: weighted fair queuing shares spare capacity in proportion to weights, so a tenant at its limit cannot consume another's unused quota unless you deliberately allow borrowing with preemption of borrowed slots.

**Edge cases and probes.** Clock skew across gateways corrupts refill maths; use the Redis server time inside the Lua script, not client clocks. Hot tenants create hot keys; shard by tenant but accept that one tenant's key is serialised — fine, since the script is O(1). "Why not sliding-window counters?" — they approximate with two fixed windows and allow up to 2× burst at window boundaries; token bucket gives the clean $B + r\Delta t$ bound. Streaming responses complicate settlement: debit output tokens incrementally or settle at stream end with a timeout that force-settles abandoned streams, else clients hold reservations forever by never closing. Retries after 429 without jitter synchronise into thundering herds; mandate jittered backoff in client guidance and add small randomisation to Retry-After.

**Decision rules.** Always limit on three axes — RPM, TPM (reserve-and-settle), and concurrency — because each binds for a different abuse shape. Set $B$ from downstream burst tolerance (queue depth the GPU fleet can absorb), not from the minute limit; a common starting point is $B = r \times 10$ s of refill. Use centralised Redis enforcement when over-admission has contractual or cost consequences; use local buckets only when p99 admission latency budget is under ~2 ms and you can state the over-admission bound. Return 429 with Retry-After derived from deficit/$r$ plus limit/remaining headers on every response, so well-behaved clients self-throttle before hitting the wall. Alert when a tenant's 429 rate exceeds ~5% of requests — that signals a mis-set limit or a runaway client, both worth a human look.

### Sources

- Redis documentation, Token bucket rate limiter with Redis: https://redis.io/docs/staging/DOC-6349-use-case-rate-limiter/develop/use-cases/rate-limiter/
- Fielding et al., RFC 9110 HTTP Semantics (429 Too Many Requests): https://www.rfc-editor.org/rfc/rfc9110.html

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

token-bucket with distributed state

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Fairness: weighted fair queuing under contention, priority tiers, 429 with Retry-After and limit headers. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around token-bucket with distributed state: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Limits on both requests/min and tokens/min (input+output), per tenant and per model; token bucket or sliding window. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to token-bucket with distributed state; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Distributed: Redis-backed counters with Lua atomicity, or local buckets with periodic sync accepting approximation — state trade-off. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on token-bucket with distributed state.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Rate limiter design”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is token-bucket with distributed state. I would start by limits on both requests/min and tokens/min (input+output), per tenant and per model; token bucket or sliding window. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

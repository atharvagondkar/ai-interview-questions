---
title: Cost and latency at the customer
group: Forward Deployed Engineering
order: 105
---
# Cost and latency at the customer

> Category: Inference / cost · Difficulty: medium · Company: — · Status: interviewer-published · Sourcename: Khyati Thakur — LinkedIn FDE interview questions (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Customer's AI feature is too slow and too expensive. Your optimisation plan in their environment?

## Solution

### Points

- Measure: token counts in/out, model mix, retry rate, cache hits, p95 latency breakdown by stage.
- Levers: context trimming, prefix caching, small-model routing, output caps, batching, quantisation/self-host break-even.
- Quality gate: golden set from customer cases before/after each change.
- Report cost per successful task to customer, with options priced (quality vs cost tiers).

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is profile first: tokens, model, retries, idle capacity.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Measure first: tokens in/out | model mix | retry rate
cache hits | p95 latency broken down by stage
                        |
                        v
Levers, applied one at a time:
context trimming | prefix caching | small-model routing
output caps | batching | quantisation/self-host break-even
                        |
                        v
Golden set from customer cases gates every change
                        |
                        v
Report cost per successful task; quality/cost tiers priced
```

## Deep dive — derivations, edge cases and decision rules

Split the bill before touching the model. For one request, let $n_{in}$ and $n_{out}$ be input and output tokens, $p_{in}$ and $p_{out}$ their unit prices, $h$ the cached fraction of the prefix, $d$ the cached-token discount, and $r$ the retry multiplier (1 plus the retry rate, roughly, if retries repeat the whole call). Cost per *successful* task, the only denominator a customer should accept, divides by the task success rate $s$:

$$C_{success} = \frac{r\,[\,n_{in}p_{in}(1-hd) + n_{out}p_{out}\,] + C_{tools} + C_{review}}{s}$$

This exposes three non-obvious facts. First, a cheaper model that drops $s$ from 0.90 to 0.80 can raise $C_{success}$ even while the token bill falls, because retries and human review re-enter the numerator. Second, prefix caching only discounts the *shared, byte-identical* prefix: putting a timestamp, user name, or retrieved chunk before the static instructions destroys the hit, so prompt layout is a billing decision. Third, latency decomposes differently from cost: $T = T_{queue} + T_{prefill}(n_{in}) + n_{out}/v_{decode} + T_{tools}$, where prefill is parallel and fast per token while decode is serial, so output length usually dominates tail latency even though input tokens dominate many invoices. Amdahl's law then caps each lever: halving a stage that is 20% of p95 latency buys at most 10% end-to-end.

**Hypothetical sensitivity (illustrative numbers only).** Suppose 50,000 requests/day, a large model at ₹1.80/request and a small model at ₹0.30, with 65% of traffic routable to the small model and 8% of routed requests escalating back to the large one after a failed quality check. Saving per routed request is $1.50 - 0.08 \times 1.80 = ₹1.356$, i.e. about ₹44,070/day. If building and evaluating the router costs a hypothetical ₹9,00,000 all-in, break-even is $9{,}00{,}000 / 44{,}070 \approx 20.4$ days. Pure arithmetic says escalation could rise to $1.50/1.80 = 83\%$ before savings vanish, but quality binds far earlier: if escalation signals small-model failure, $s$ in the denominator is already degrading. On latency, if p95 is 9.0s (queue 1.2s, prefill 2.8s, decode 4.6s at ~150 tokens/s, tools 0.4s), trimming output from 700 to 450 tokens saves $250/150 \approx 1.7$s, whereas trimming 2,000 input tokens might save under 0.5s of prefill — so cap output first when users complain about speed, trim context first when finance complains about spend.

Edge cases interviewers probe: "What if the customer is on a fixed-price contract, so savings accrue to you, not them?" — answer with shared-savings or tiered pricing, and note the incentive to over-trim. "Cache hit rate is 90% but cost barely moved?" — check whether the cached prefix is short relative to uncached retrieved context, and whether retries bypass the cache. "p50 is fine, p95 is terrible?" — look for queueing at peak concurrency, one slow tool, or a long-output slice; report latency by segment, not one percentile. "Self-host to cut cost?" — demand utilisation: an idle GPU at 15% utilisation is usually dearer per token than an API, and you inherit on-call.

Decision rules: if cached prefix is under 30% of input tokens, restructure prompt order before negotiating prices. If output tokens exceed 40% of request cost, impose output caps and stop sequences before switching models. If a lever moves golden-set success by more than 1 percentage point downward, reject it regardless of saving, unless the customer explicitly buys the cheaper tier. If sustained utilisation would exceed ~60% for at least six months, model self-hosting; below that, stay on API. If p95 latency breaches the workflow's decision window (say 10s for a chat surface), fund decode-side fixes before prefill-side ones. Finally, re-baseline monthly: provider price cuts and model refreshes move every break-even above, so a routing table tuned in January can quietly become the expensive option by June if nobody re-runs the arithmetic.

### Sources

- OpenAI, prompt caching guide: https://platform.openai.com/docs/guides/prompt-caching
- Kwon et al., PagedAttention / vLLM (arXiv:2305.04869): https://arxiv.org/abs/2305.04869

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

profile first: tokens, model, retries, idle capacity

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Levers: context trimming, prefix caching, small-model routing, output caps, batching, quantisation/self-host break-even. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Quality gate: golden set from customer cases before/after each change. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around profile first: tokens, model, retries, idle capacity: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Measure: token counts in/out, model mix, retry rate, cache hits, p95 latency breakdown by stage. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where profile first: tokens, model, retries, idle capacity needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Cost and latency at the customer”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is profile first: tokens, model, retries, idle capacity. I would start by measure: token counts in/out, model mix, retry rate, cache hits, p95 latency breakdown by stage. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

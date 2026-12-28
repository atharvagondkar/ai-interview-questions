---
title: 10× capability at 10× cost
group: AI Product Manager
order: 9
---
# 10× capability at 10× cost

> Category: AI strategy / economics · Difficulty: hard · Company: Not named in source · Status: single report · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A new model is 10× more capable but 10× more expensive per query. Where do you deploy it, where not, and how do you price it?

## Solution

### Points

- Segment queries by value: high-stakes reasoning (legal, medical, code, finance) gets the big model; classification/extraction/formatting stays on small models.
- Cascade/router design: small model first, escalate on low confidence or complexity signals; measure escalation rate and quality lift per rupee.
- Pricing: tier by outcome/task, not tokens, for end users; usage caps and caching to bound COGS; watch gross margin per cohort.
- Eval: quality gain must be measured on your golden set — 10× capability on benchmarks may be 1.1× on your tasks.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “10× capability at 10× cost”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — routing by value per query, not capability worship — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical: 1M queries/day, small model ₹0.08/query vs big ₹0.80. Routing 5% to big = ₹40k+₹76k ≈ ₹1.16L/day vs ₹8L all-big — router quality is the margin.

## Diagram

```text
Incoming query
      |
      v
[Router: value / stakes / complexity / confidence]
      |                              |
      v                              v
[Small model: classify,       [10x model: legal, medical,
 extract, format]              code, finance reasoning]
      |                              |
      +--- low confidence escalate --+
      |
      v
Quality lift on golden set per rupee; price by outcome/task
Caps + caching bound COGS; margin watched per cohort
```

## Deep dive — derivations, edge cases and decision rules

“Ten times more capable” is a benchmark sentence, not a product quantity. What you can spend against is the change in success probability on your own task distribution, multiplied by the value of a success and the cost of a failure. For a query class with value $v$ per correct outcome, failure cost $f$, small-model success $s_S$, big-model success $s_B$, and costs $c_S$, $c_B$, routing to the big model is justified when

$$
(s_B-s_S)(v+f) > c_B-c_S
$$

Note what is absent: the capability multiplier. If $s_S=0.93$ and $s_B=0.95$ on formatting and extraction, the two-point gain must pay for a tenfold cost; if $s_S=0.55$ and $s_B=0.85$ on multi-step legal or code reasoning with expensive failures, the same price is trivial. This is why segmentation by task value and failure cost precedes any discussion of tiers, and why a router/cascade — small first, escalate on low confidence, complexity signals, or verifier disagreement — is usually the margin itself. The router is a classifier with its own error costs: false escalation wastes money, false non-escalation loses the quality you bought.

Latency and reliability belong in the same equation. A big model that doubles p95 latency may reduce completion enough to erase its accuracy gain in an interactive surface, while being obviously right in an asynchronous batch job. Caching, prompt compression, and distilling big-model outputs into small-model training data change $c_B$ exposure over time; the deployment decision is a portfolio that should shift as prices fall, not a one-time bet.

**Hypothetical sensitivity example.** Hypothetically, 1 million queries daily: small model ₹0.08, big ₹0.80. All-small costs ₹80,000 daily; all-big ₹8,00,000. A router escalating 8% costs $920{,}000\times0.08 + 80{,}000\times0.80 = ₹73{,}600+₹64{,}000=₹1{,}37{,}600$. Suppose escalated queries gain 25 points of success and each extra success is worth ₹40 in avoided human rework: extra successes $=80{,}000\times0.25=20{,}000$, value ₹8,00,000, against incremental cost over all-small of ₹57,600 — overwhelmingly worth it. Now suppose the router is sloppy and escalates 30%, mostly easy queries gaining 3 points: extra successes $=300{,}000\times0.03=9{,}000$, value ₹3,60,000, incremental cost $=₹2{,}96{,}000-₹80{,}000=₹2{,}16{,}000$; still positive but fragile. Break-even success gain at 8% escalation is $57{,}600/(80{,}000\times40)=1.8$ points; at 30% escalation it is $2{,}16{,}000/(300{,}000\times40)=18$ points. Sensitivity moral: router precision matters more than the headline model price.

Probes: “Users will just choose the best model.” Then price the choice: outcome-based tiers, included big-model credits, and caps, so heavy users fund their COGS instead of being subsidised by light users. “Benchmarks say it is 10x better at reasoning.” Demand the delta on your golden set by slice; benchmark contamination and distribution mismatch routinely shrink claimed gains. “What about a mid model?” The cascade generalises — the decision rule is marginal success per rupee at each rung. “Prices will fall next quarter.” Sign shorter commitments, keep the router model-agnostic, and re-run the routing thresholds on a schedule rather than hard-coding today's prices into the product.

Decision rules: if $(s_B-s_S)(v+f) \le c_B-c_S$ for a query class on measured golden-set deltas, then that class stays on the small model regardless of benchmark claims. If escalation rate rises without success gain, then the router threshold is tightened before any price increase. If a cohort's gross margin turns negative at included credits, then reprice that cohort or cap big-model use, do not degrade quality silently for everyone. If p95 latency breaches the surface budget, then big-model use moves asynchronous or behind an explicit “deep analysis” action the user chooses.

### Sources

- FrugalGPT, cost-aware LLM cascades: https://arxiv.org/abs/2305.05176
- RouteLLM, learning to route between models: https://arxiv.org/abs/2406.18665

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

routing by value per query, not capability worship

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Pricing: tier by outcome/task, not tokens, for end users; usage caps and caching to bound COGS; watch gross margin per cohort. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around routing by value per query, not capability worship: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Segment queries by value: high-stakes reasoning (legal, medical, code, finance) gets the big model; classification/extraction/formatting stays on small models. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to routing by value per query, not capability worship; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Cascade/router design: small model first, escalate on low confidence or complexity signals; measure escalation rate and quality lift per rupee. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove routing by value per query, not capability worship, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “10× capability at 10× cost”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is routing by value per query, not capability worship. I would start by segment queries by value: high-stakes reasoning (legal, medical, code, finance) gets the big model; classification/extraction/formatting stays on small models. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

---
title: AI feature pricing and unit economics
group: AI Product Manager
order: 28
---
# AI feature pricing and unit economics

> Category: Pricing / economics · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Price an AI copilot add-on for a SaaS product. How do you set price, packaging and usage limits?

## Solution

### Points

- Value metric: hours saved / tasks completed per seat; price as % of value, benchmarked against human cost of the job.
- Cost side: inference per active seat varies 100× between light/heavy users — fair-use caps, pooled credits, model routing to protect margin.
- Packaging: include in top tier to defend against competitors vs add-on for revenue; decide by churn/expansion evidence.
- Watch: gross margin per cohort, power-user concentration, downgrade behaviour when caps bite.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “AI feature pricing and unit economics”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — price on value, cap on cost variance — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical: copilot saves 4 hrs/mo at ₹800/hr loaded = ₹3,200 value; price ₹999/seat, inference cost ₹180 median / ₹1,400 p95 — caps + routing keep p95 margin positive.

## Diagram

```text
Value: hours saved / tasks per seat vs human cost
        |
        v
Price as % of value  <-- packaging: top tier vs add-on
        |
        v
Cost: inference per active seat (light vs heavy: 100x)
        |
        v
Fair-use caps + pooled credits + model routing
        |
        v
Watch: gross margin/cohort, power-user concentration,
       downgrades when caps bite
```

## Deep dive — derivations, edge cases and decision rules

AI add-on pricing breaks the SaaS assumption that marginal cost per seat is near zero. Inference cost varies by orders of magnitude between a seat that asks two questions monthly and an agent workflow running all day, so a flat seat price creates adverse selection: heavy users adopt enthusiastically, light users subsidise them, and gross margin becomes a function of your most expensive customers' imagination. Pricing must therefore do three jobs at once — capture a share of value created, bound cost variance, and remain simple enough that buyers can predict the bill. Value-based anchoring sets the headline price; pooled credits, fair-use caps and model routing defend the margin; packaging decides whether the feature is a revenue line or a churn shield inside the top tier.

Seat-level margin is

$$M_s = P - \sum_{t} q_{s,t}\, c_t - C_{\text{support},s}$$

where $P$ is seat price, $q_{s,t}$ is usage of task type $t$ by seat $s$ and $c_t$ is inference cost per task after routing. The distribution of $M_s$, not its mean, is the product problem: if the top $5\%$ of seats consume $60\%$ of inference, caps and overage pricing are existential, while if usage is tight, simplicity wins and metering only adds friction. Routing cheap tasks to small models and reserving frontier models for hard tasks compresses $c_t$ variance without users noticing, provided quality per task type is evaluated rather than assumed.

Hypothetical sensitivity example: price is $\$25$ per seat monthly across $10{,}000$ seats, revenue $\$250{,}000$. Usage cohorts: $70\%$ light seats cost $\$1.50$ inference, $25\%$ medium cost $\$8$, $5\%$ heavy cost $\$70$. Blended inference cost per seat is $0.7(1.50)+0.25(8)+0.05(70)=1.05+2.00+3.50=\$6.55$, total $\$65{,}500$, gross margin before support about $74\%$. But heavy seats each lose $\$45$ monthly, totalling $500 \times 45=\$22{,}500$ of cross-subsidy. Break-even heavy-seat share, holding light/medium mix, solves roughly when blended cost reaches, say, a $70\%$ margin ceiling of $\$7.50$ per seat: moving one percentage point from medium to heavy adds $0.01 \times (70-8)=\$0.62$ per seat, so only about $1.5$ extra points of heavy share breach the ceiling. Sensitivity: routing $60\%$ of heavy-seat tasks to a model at one-fifth cost cuts heavy cost to $0.4(70)+0.6(14)=\$36.40$, restoring margin headroom and delaying caps that users hate.

Edge cases interviewers probe: a customer demanding unlimited usage in an enterprise contract needs pooled credits with true-up, not a blank cheque denominated in tokens. Downgrade behaviour when caps bite mid-month can destroy trust, so soft caps, admin alerts and grace pools beat hard cutoffs for knowledge-work tools. Competitor bundling may force inclusion in the top tier even at thin margin; then the metric shifts from add-on revenue to churn and expansion defence, measured with holdouts rather than asserted. Price increases as models improve are hard to justify when inference costs fall, so anchor renewals to measured hours saved per account.

Decision rules: if the top $5\%$ of seats drive margin below target, then introduce pooled credits and routing before raising headline price; if value evidence shows hours saved worth under twice the price, then the price, not the marketing, is wrong; if bundling defends more expansion revenue than add-on sales create, then bundle and measure churn honestly. Never sell unlimited inference at a fixed seat price without a contractual fair-use boundary.

Metering design is a trust surface: admins need real-time usage visibility by team, alerts before caps bite, and invoices that map credits to recognisable tasks rather than raw tokens nobody can budget. Publish the routing policy in plain language — which tasks use which model class and what quality difference to expect — because discovering silent downgrades during a renewal negotiation costs more trust than any cap. Predictability, not cheapness, is what enterprise buyers repeatedly pay a premium for.

### Sources

- OpenAI API pricing: https://openai.com/api/pricing/
- Anthropic pricing: https://www.anthropic.com/pricing

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

price on value, cap on cost variance

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Cost side: inference per active seat varies 100× between light/heavy users — fair-use caps, pooled credits, model routing to protect margin. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Packaging: include in top tier to defend against competitors vs add-on for revenue; decide by churn/expansion evidence. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around price on value, cap on cost variance: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Value metric: hours saved / tasks completed per seat; price as % of value, benchmarked against human cost of the job. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove price on value, cap on cost variance, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “AI feature pricing and unit economics”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is price on value, cap on cost variance. I would start by value metric: hours saved / tasks completed per seat; price as % of value, benchmarked against human cost of the job. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

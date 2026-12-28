---
title: AI feature cannibalises the core metric
group: AI Product Manager
order: 32
---
# AI feature cannibalises the core metric

> Category: Metrics / strategy · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your AI summary feature lifts satisfaction but reduces page views/ad revenue. How do you decide ship or kill?

## Solution

### Points

- Reframe: page views are a proxy; measure retention, return frequency, subscription conversion — does summary make users come back more?
- Experiment design: long-run holdout, cohort LTV, advertiser impact; short A/B will mislead on habit formation.
- Competitive reality: if you don't summarise, an assistant elsewhere will — losing the session entirely is worse than losing page views.
- Decision rule: ship if 90-day retention/LTV neutral-positive; monetise the summary surface (sponsored, premium) rather than blocking it.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “AI feature cannibalises the core metric”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — short-term metric vs long-term user value — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
AI summary ships -> satisfaction up, page views down
        |
        v
Long-run holdout (short A/B misleads on habit)
        |
        v
90-day retention / return frequency / LTV / advertiser hit
        |
   +----+----+
   v         v
Neutral+   Negative
   |         |
   v         v
Ship; monetise   Reconsider surface;
summary surface  rival assistant may take
                 the whole session anyway
```

## Deep dive — derivations, edge cases and decision rules

When an AI summary lifts satisfaction but cuts page views, the conflict is usually between a proxy metric and the asset the proxy was meant to represent. Page views monetise attention in the short run, but the durable asset is a user who returns, trusts the source and eventually subscribes or tolerates advertising. A summary that answers faster may reduce views per session while increasing sessions per month, in which case killing it to protect page views optimises the accounting period and liquidates the franchise. The opposite is also possible: summaries may train users to extract value without ever forming a habit or seeing monetisation, especially if a third-party assistant becomes the habitual surface. The PM task is distinguishing these causal stories with an experiment long enough for habit formation, not defending whichever metric your team owns.

Decompose monthly revenue per user as

$$R = S \times V \times r + P(\text{subscribe}) \times ARPU_{\text{sub}}$$

where $S$ is sessions per month, $V$ is page views per session, $r$ is ad revenue per view and the second term captures subscription conversion. The summary moves every term in different directions: $V$ falls, $S$ may rise with satisfaction, subscription probability may rise with trust or fall if free summaries satisfy the need. A two-week A/B test measures $V$ precisely and $S$ barely, because return behaviour needs weeks to express; hence a long-run holdout with cohort lifetime value is the honest design, pre-registering the horizon at which the decision will be made so short-term revenue pressure cannot move the goalposts.

Hypothetical sensitivity example: baseline user has $S=10$ sessions monthly, $V=4$ views, $r=\$0.02$ per view, so ad revenue is $10 \times 4 \times 0.02=\$0.80$ monthly; subscription probability $1.5\%$ at $\$10$ adds $\$0.15$, total $\$0.95$. With summaries, views per session fall $30\%$ to $2.8$, sessions rise $12\%$ to $11.2$, ad revenue becomes $11.2 \times 2.8 \times 0.02\approx\$0.627$, a loss of about $\$0.173$. Subscription probability must rise by $0.173/10=1.73$ percentage points, to $3.23\%$, to break even on this horizon. Sensitivity: if sessions rise $25\%$ instead of $12\%$, ad revenue is $12.5 \times 2.8 \times 0.02=\$0.70$ and required subscription lift falls to $1.0$ point; if ad rate $r$ doubles for premium inventory, the cannibalisation loss doubles and the summary must earn its place through retention or direct monetisation of the summary surface itself, such as sponsored placements clearly labelled or a premium tier.

Edge cases interviewers probe: publisher or creator supply may collapse if summaries consume content without sending traffic, so ecosystem health and attribution are guardrails, not externalities. Summary errors attached to your brand damage trust more than a misleading headline the user chose to click, requiring accuracy slices and correction paths. Competitive counterfactual matters: if users will get summaries from an assistant elsewhere, refusing to summarise may lose the whole session, making the relevant comparison summary-versus-absence rather than summary-versus-old-page-views. Advertiser impact needs honest communication, since quietly degrading inventory quality to hit a product goal burns the revenue relationship.

Decision rules: if ninety-day retention and cohort lifetime value are neutral-to-positive in the holdout, then ship despite page-view decline; if lifetime value is negative and no summary-surface monetisation closes the gap, then restrict summaries to segments where they pay; if supply-side partners are harmed beyond agreed thresholds, then add attribution, traffic-sharing or opt-outs before scaling. Decide on the pre-registered horizon, not on the first scary weekly revenue chart.

Segmentation often dissolves the apparent dilemma: heavy readers may value summaries as triage and click more deeply on what survives, while casual visitors may substitute summaries for visits entirely. Reporting the blended effect forces one policy on both groups; slicing by prior engagement, subscription status and topic lets you ship summaries where they grow the franchise and restrict them where they merely harvest it. The experiment should be powered for those segments in advance, not sliced hopefully after a confusing headline result.

### Sources

- InstructGPT paper: https://arxiv.org/abs/2203.02155
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

short-term metric vs long-term user value

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around short-term metric vs long-term user value: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Reframe: page views are a proxy; measure retention, return frequency, subscription conversion — does summary make users come back more? Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to short-term metric vs long-term user value; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Experiment design: long-run holdout, cohort LTV, advertiser impact; short A/B will mislead on habit formation. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Competitive reality: if you don't summarise, an assistant elsewhere will — losing the session entirely is worse than losing page views. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove short-term metric vs long-term user value, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “AI feature cannibalises the core metric”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is short-term metric vs long-term user value. I would start by reframe: page views are a proxy; measure retention, return frequency, subscription conversion — does summary make users come back more? I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

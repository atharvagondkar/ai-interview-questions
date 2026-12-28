---
title: Feedback loop to core product
group: Forward Deployed PM
order: 84
---
# Feedback loop to core product

> Category: Product feedback · Difficulty: medium · Company: — · Status: practice-style · Sourcename: ProductInterview — forward deployed PM interview guide

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Account requests keep arriving as one-offs. Design the loop that turns deployment learning into core product.

## Solution

### Points

- Tag every request: generalisable platform, config, integration, true one-off — with account count and revenue attached.
- Monthly synthesis to core PM with evidence (usage, eval failures, win/loss), not anecdote forwarding.
- Close loop with accounts: shipped / planned / won't-build with reasoning — silence kills trust.
- Measure: % of deployment effort that becomes reusable; target rising quarter over quarter.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is generalise or explicitly bespoke.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Account request arrives
        |
        v
Tag: platform | config | integration | true one-off
     + account count + revenue attached
        |
        v
Monthly synthesis to core PM with evidence
(usage, eval failures, win/loss -- not anecdotes)
        |
        v
Decision: shipped | planned | won't build (+ reasoning)
        |
        v
Close loop with every requesting account
        |
        v
Measure: % of deployment effort becoming reusable
```

## Deep dive — derivations, edge cases and decision rules

The mechanism is a classification-and-amortisation loop. Every deployment request carries a build cost $b$ if done bespoke, a higher platform cost $B$ if generalised, and a maintenance tail. Generalising pays when the same underlying need recurs across enough accounts that avoided bespoke builds exceed the extra platform investment. If $n$ accounts will need it, bespoke total is roughly $n \cdot b$ plus $n$ separate maintenance streams, while platform total is $B + n \cdot c$ where $c$ is per-account configuration cost. The break-even recurrence is therefore $n^{*} = B/(b-c)$, and the forward-deployed team's real job is estimating $n$ honestly from tagged evidence rather than from whoever shouted loudest. Tagging must capture the underlying job, not the requested feature: three accounts asking for different exports may share one need — auditable data egress — which is the platform primitive. Weight recurrence by revenue and by probability the segment repeats, and discount requests from a single idiosyncratic workflow whose regulatory or data shape will not recur.

$$n^{*} = \frac{B}{b - c}, \qquad \text{generalise if } \mathbb{E}[n] > n^{*} \text{ within the planning horizon}$$

Track also the reuse ratio: deployment hours spent on artefacts later reused elsewhere divided by total deployment hours. A rising ratio proves the loop works; a flat one means tagging is theatre.

**Hypothetical sensitivity (invented numbers, distinct from the example above).** Suppose a bespoke connector costs $b=3$ engineer-weeks per account, a generalised connector framework costs $B=10$ weeks, and per-account configuration afterwards costs $c=0.5$ weeks. Then $n^{*}=10/(3-0.5)=4$ accounts. If tagged demand shows 2 committed accounts and 5 probable ones at 50% each, $\mathbb{E}[n]=2+2.5=4.5>4$, so generalise — narrowly. Sensitivity: if configuration actually takes $c=1.5$ weeks because each customer's auth differs, $n^{*}=10/1.5 \approx 6.7$ and the same demand no longer clears; the correct move is a shared auth abstraction first, shrinking $c$, then the framework. If bespoke cost drops to $b=2$ weeks via a template, $n^{*}=10/1.5 \approx 6.7$ again — templates can rationally delay platform work, which is a feature, not a failure.

Edge cases interviewers probe: a lighthouse account's one-off may still be worth building if its logo unlocks a segment, but book it as sales cost with a sunset review; security or compliance primitives should be generalised immediately regardless of $n$, because bespoke variants multiply audit surface; core product may reject a well-evidenced request for roadmap reasons, and the loop must still return a reasoned won't-build to accounts; feedback volume is biased toward large, vocal accounts, so normalise by account count and segment; eval failures are product signal too, and should enter the same taxonomy as feature requests.

Govern the taxonomy or it decays into free-text noise: one owner reviews new tags weekly, merges synonyms such as three names for audit export, and publishes a short digest showing counts, revenue attached, and disposition for every cluster above threshold. Require each request record to link evidence — a ticket, eval failure, or usage trace — because unlinked requests are opinions and cannot be weighted against linked ones. Quarterly, sample closed won't-build items and check whether later account churn or lost deals suggest the call was wrong; that audit keeps the loop honest.

Decision rules: if $\mathbb{E}[n]$ exceeds $n^{*}$ within two quarters, then propose platform work with the tagged evidence attached; if a request recurs in 3 accounts but stays below $n^{*}$, then build a template or playbook, not a framework; if reuse ratio stays below $20\%$ for two quarters, then audit tagging quality before adding process; if core product has not responded within one monthly cycle, then escalate with revenue-weighted demand, not anecdotes; if a bespoke build exceeds 4 engineer-weeks, then require a written generalisation or sunset decision before starting.

### Sources

- [Atlassian: Product critique](https://www.atlassian.com/agile/product-management/product-critique)
- [Atlassian: Service and development feedback loop](https://www.atlassian.com/blog/it-teams/4-atlassian-tips-to-help-you-bring-your-service-and-development-teams-together)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

generalise or explicitly bespoke

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around generalise or explicitly bespoke: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Tag every request: generalisable platform, config, integration, true one-off — with account count and revenue attached. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to generalise or explicitly bespoke; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Monthly synthesis to core PM with evidence (usage, eval failures, win/loss), not anecdote forwarding. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove generalise or explicitly bespoke and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Feedback loop to core product”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is generalise or explicitly bespoke. I would start by tag every request: generalisable platform, config, integration, true one-off — with account count and revenue attached. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

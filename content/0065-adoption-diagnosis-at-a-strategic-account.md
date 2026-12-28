---
title: Adoption diagnosis at a strategic account
group: Forward Deployed PM
order: 65
---
# Adoption diagnosis at a strategic account

> Category: Adoption · Difficulty: hard · Company: — · Status: practice-style · Sourcename: ProductInterview — forward deployed PM interview guide

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A strategic account bought your AI product; licences are deployed but weekly usage is 8%. Diagnose and fix adoption in 30 days.

## Solution

### Points

- Segment usage by team/role/workflow; interview non-users and power users separately; watch real work, don't survey opinions.
- Hypotheses: wrong workflow fit, slow/wrong answers on their data, no champion, fear of looking incompetent, access/permissions friction.
- Fix by cause: embed in existing tool, fix top-20 failing queries, champion enablement + office hours, exec comms tied to team goals.
- Metric: weekly active operators in target workflow + task success; report to sponsor with before/after and next wedge.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is usage failure is usually workflow, trust or champion failure — find which.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Licences deployed, weekly usage 8%
        |
        v
Segment by team/role/workflow --> shadow real work
        |                              |
        v                              v
Non-users interviewed          Power users interviewed
        +--------------+---------------+
                       v
Cause? fit | answer quality | champion | access | trust
                       |
        +--------------+---------------+
        v              v               v
Embed in tool    Fix top-20 queries  Champions+office hrs
        +--------------+---------------+
                       v
Weekly active operators + task success --> sponsor report
```

## Deep dive — derivations, edge cases and decision rules

### Decompose 8% before you try to raise it

Weekly usage is not one behaviour; it is a chain of conditional probabilities. Let $N$ be licensed operators, $p_a$ the share who can actually authenticate and see their data, $p_k$ the share who know which task the product is for, $p_t$ the share who try it in a real week, $p_s$ the share whose attempt succeeds well enough to finish the job, and $p_r$ the share who return the following week. Then

$$ \mathrm{WAU} = N \cdot p_a p_k p_t p_s p_r, \qquad \ln \mathrm{WAU} = \ln N + \sum_i \ln p_i $$

The logarithm matters operationally: a factor at 0.40 contributes $\ln 0.40 \approx -0.92$ of drag, while one at 0.90 contributes only $-0.11$, so the smallest conditional term, not the loudest complaint, caps the product. Measure each term with a different instrument — identity and permission logs for $p_a$, a five-person task-knowledge check for $p_k$, first-attempt telemetry for $p_t$, graded task completion for $p_s$, and cohort retention for $p_r$ — because a survey collapses all five into one opinion. Note also that 8% of licences can hide concentration: if one department is at 55% and four are near 2%, you have a replication problem (copy that department's workflow, champion and data), whereas a uniform 8% everywhere signals a product-level fit or trust problem. Always report the distribution across teams, never only the account mean.

### Hypothetical sensitivity: what must the fix deliver?

Hypothetical example, invented numbers: 2,400 licences, so 8% is 192 weekly actives. Suppose a four-week intervention — two embedded champions, office hours, and fixing the top failing queries — costs \$18,000 fully loaded, and each incremental weekly active operator saves a validated \$35 per week in handling time. Break-even incremental actives are $\$18{,}000 / (\$35 \times 4) \approx 129$, i.e. usage must reach about 321 actives (13.4%) within the month merely to cover the intervention, before licence value is counted. Sensitivity: if realised saving is only \$20 per active-week, break-even rises to 225 extra actives (17.4% usage); if champions lift $p_t$ but $p_s$ stays at 0.45 because answers on this account's documents are weak, extra trials churn and you will see a week-one spike decaying by week three — the signature that spend should move from enablement to retrieval quality. Present this arithmetic to the sponsor in week one so "adoption improved" has a pre-agreed numeric meaning.

### Probes interviewers use here

- "Usage doubled after training — did you succeed?" Answer: only if $p_s$ and $p_r$ held; check task success and week-4 retention of the trained cohort against an untrained control team, since novelty inflates trials.
- "The sponsor wants a mandate from leadership." A mandate raises $p_t$ while masking low $p_s$; propose mandating the workflow outcome (e.g. tickets drafted with citations) rather than tool logins, and keep an opt-out path that surfaces failures.
- "Power users love it; everyone else ignores it." Inspect whether power users have cleaner data, broader permissions or a different job; the gap often sits in $p_a$, invisible from the buyer side.
- "What if usage is low because the task is monthly, not weekly?" Then weekly actives is the wrong denominator; redefine activation per task cycle before judging the account.

### Decision rules

- If $p_a < 0.85$, then fix access and permissions before any training spend; training people who cannot log in burns credibility.
- If $p_s < 0.60$ on the account's own top-50 tasks, then pause rollout expansion and fund answer quality; more trials of a failing tool create detractors.
- If one team exceeds 40% weekly usage while peers sit below 10%, then clone that team's workflow and champion model before designing anything new.
- If by day 30 incremental actives are below the break-even line you agreed with the sponsor, then shrink the licence footprint or re-scope the wedge rather than asking for more enablement budget.

### Sources

- [Microsoft, Drive Microsoft 365 Copilot adoption throughout your organization](https://learn.microsoft.com/en-us/training/modules/implement-microsoft-365-copilot/8-drive-microsoft-365-copilot-adoption)
- [NIST, AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

usage failure is usually workflow, trust or champion failure — find which

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Segment usage by team/role/workflow; interview non-users and power users separately; watch real work, don't survey opinions. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to usage failure is usually workflow, trust or champion failure — find which; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Hypotheses: wrong workflow fit, slow/wrong answers on their data, no champion, fear of looking incompetent, access/permissions friction. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Fix by cause: embed in existing tool, fix top-20 failing queries, champion enablement + office hours, exec comms tied to team goals. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove usage failure is usually workflow, trust or champion failure — find which and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Adoption diagnosis at a strategic account”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is usage failure is usually workflow, trust or champion failure — find which. I would start by segment usage by team/role/workflow; interview non-users and power users separately; watch real work, don't survey opinions. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

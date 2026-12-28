---
title: Sync employee systems into one product
group: Forward Deployed Engineering
order: 97
---
# Sync employee systems into one product

> Category: Decomposition · Difficulty: medium · Company: Palantir · Status: single report · Sourcename: Open-FDE — FDE interview question bank

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A company has employee data scattered across HR, IT and project systems. Design a product that syncs them into one usable view.

## Solution

### Points

- Clarify users/decisions: who looks up what, how often, what breaks today (onboarding, access, org charts).
- Entities + identity resolution: employee ID mapping across systems, conflict rules, survivorship per field.
- Sync design: CDC/batch per source, schema drift handling, data quality checks, lineage per field.
- MVP: read-only unified profile + search; write-back later with ownership rules. Pilot with one department.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is identity resolution and source-of-truth decisions.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
HR system ----+   IT system ----+   Project system ----+
              |                 |                     |
              v                 v                     v
        Source adapters: CDC or batch per source
                        |
                        v
Identity resolution: employee ID mapping across systems
conflict rules + survivorship decided per field
                        |
                        v
Schema-drift handling + data-quality checks + lineage
                        |
                        v
MVP: read-only unified profile + search (one dept pilot)
Write-back later, only with field ownership rules
```

## Deep dive — derivations, edge cases and decision rules

Identity resolution is a classification problem disguised as plumbing. For a candidate pair of records from, say, HR and IT, each compared field $i$ (surname, date of birth, manager, location) either agrees or disagrees. In the Fellegi–Sunter formulation, let $m_i$ be the probability field $i$ agrees given the pair is truly the same person, and $u_i$ the probability it agrees given two different people. Assuming fields are conditionally independent, the log-likelihood-ratio weight is additive:

$$W = \sum_i \left[ a_i \log_2\frac{m_i}{u_i} + (1-a_i)\log_2\frac{1-m_i}{1-u_i} \right]$$

where $a_i=1$ on agreement. This derivation explains intuitions candidates often assert without proof: agreement on date of birth is strong evidence because $u_i$ is tiny (roughly $1/15000$ across a working-age span), whereas agreement on office city is weak because $u_i$ may be $0.4$. It also shows why a shared corporate email prefix derived from a common name must not be double-counted with the name itself — the independence assumption fails, so correlated fields need joint weights or one must be dropped. Blocking (only comparing pairs sharing, e.g., a birth year or surname key) is what makes this tractable: $50{,}000$ records imply about $1.25\times10^9$ naive pairs, but blocks of average size $20$ cut comparisons by roughly three orders of magnitude, at the price of missing any true pair whose blocking key itself contains a typo, which is why two overlapping blocking passes are standard. Survivorship is a separate, per-field decision: HR owns legal name and employment status, IT owns account state and last logon, the project system owns allocations. A single "most recent wins" rule silently lets a stale project roster resurrect a terminated employee, so freshness must be judged against each source's own change-data-capture lag, and deletions need tombstones that propagate faster than ordinary updates.

**Hypothetical worked example (all figures invented for illustration).** Suppose $52{,}000$ HR records, $41{,}000$ IT accounts and $38{,}000$ project profiles. Deterministic matching on employee ID links $88\%$; probabilistic matching above a high threshold links another $9\%$; $3\%$ (about $1{,}560$ people) fall into a steward queue. At $12$ minutes per review and a loaded cost of $\$60$/hour, clearing that queue once costs $1{,}560 \times 0.2 \times 60 = \$18{,}720$. Now the break-even for lowering the auto-match threshold: assume each false merge (two people fused into one profile, with access consequences) costs $\$4{,}000$ in investigation and remediation, while each avoided manual review saves $\$12$. Auto-matching a marginal pair with true-match probability $p$ is worthwhile only when $(1-p)\times 4000 < 12$, i.e. $p > 0.997$. That arithmetic, not a round-number similarity score, should set the threshold — and it implies the queue is a feature, not a failure. Sensitivity: if false-merge cost were only $\$400$ (read-only directory, no access provisioning), the break-even drops to $p>0.97$, and far more aggressive automation is rational.

Edge cases interviewers probe: "What about rehires and contractors converting to employees?" — answer with a persistent person ID distinct from any employment-episode ID, so history survives status changes. "Two employees share a name and birthdate?" — that is exactly the $u_i$ calculation; require a third discriminator before auto-merging. "HR is down for a week?" — serve last-known state with visible staleness timestamps, but never let the unified view claim someone is active based on a source older than its freshness SLA. "Who can see salary-adjacent fields?" — field-level authorisation enforced in the serving layer, because a unified profile concentrates exactly the data each source kept separate.

Decision rules: if a field has a named owning system, then that system wins regardless of recency elsewhere; if match probability is below $0.997$ for access-bearing merges (or below your derived break-even), then route to a human steward rather than guessing; if a source's CDC lag exceeds its SLA (say $15$ minutes for terminations, $24$ hours for org-chart fields), then mark affected profiles stale instead of silently serving them; if write-back is requested before field ownership is signed off by each system owner, then refuse and ship read-only, because write-back without ownership creates sync loops.

### Sources

- IETF, RFC 7644, System for Cross-domain Identity Management (SCIM) Protocol: https://www.rfc-editor.org/info/rfc7644
- Microsoft Learn, Understand how Application Provisioning in Microsoft Entra ID works: https://learn.microsoft.com/nb-no/entra/identity/app-provisioning/how-provisioning-works

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

identity resolution and source-of-truth decisions

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to identity resolution and source-of-truth decisions; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Entities + identity resolution: employee ID mapping across systems, conflict rules, survivorship per field. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Sync design: CDC/batch per source, schema drift handling, data quality checks, lineage per field. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around identity resolution and source-of-truth decisions: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where identity resolution and source-of-truth decisions needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Sync employee systems into one product”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is identity resolution and source-of-truth decisions. I would start by clarify users/decisions: who looks up what, how often, what breaks today (onboarding, access, org charts). I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

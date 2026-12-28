---
title: Model is 'getting worse' — investigate
group: Forward Deployed Engineering
order: 106
---
# Model is 'getting worse' — investigate

> Category: Debugging / evals · Difficulty: hard · Company: — · Status: interviewer-published · Sourcename: Khyati Thakur — LinkedIn FDE interview questions (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Customer says the model got worse this month. Investigation plan before anyone changes anything?

## Solution

### Points

- Reproduce: golden set scores now vs baseline; check model/prompt/index version changes in the window.
- Traffic mix: new user cohorts, query types, languages; slice quality by segment before concluding regression.
- Data: source docs changed/stale/duplicated? Permissions changed? Upstream API/schema drift?
- Perception: a few salient failures vs measured rate; share evidence, fix the real cause, add drift alerts.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is separate model, data, prompt, traffic-mix and perception.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
'Model got worse this month' -- change nothing yet
                        |
                        v
Reproduce: golden-set score now vs baseline
check model/prompt/index version changes in window
                        |
                        v
Slice by segment: new cohorts, query types, languages
(traffic-mix shift can mimic regression)
                        |
                        v
Data check: docs stale/duplicated? permissions changed?
upstream API/schema drift?
                        |
                        v
Salient failures vs measured rate --> fix cause, add alerts
```

## Deep dive — derivations, edge cases and decision rules

The aggregate score is a weighted average over segments, and that identity alone explains most "the model got worse" reports. Write overall quality as $Q = \sum_s w_s q_s$, where $w_s$ is segment $s$'s share of traffic and $q_s$ its quality. Between two periods the change decomposes exactly into a within-segment effect and a mix effect:

$$\Delta Q = \sum_s w_s^{new}(q_s^{new}-q_s^{old}) + \sum_s q_s^{old}(w_s^{new}-w_s^{old})$$

If the second term dominates, nothing regressed — harder traffic arrived (Simpson's paradox in production clothing). Only after this decomposition do you bisect the stack: freeze a golden set with fixed inputs, then replay it against each candidate change in the window (model version, prompt template, index snapshot, retrieval parameters, tool schema, temperature). Because the same cases are scored twice, use a paired comparison: discordant pairs (pass→fail versus fail→pass) carry the signal, which is far more sensitive than comparing two independent pass rates. Also quantify sampling noise before alarming anyone: detecting a genuine 3-point drop near $p=0.82$ with 80% power at 5% significance needs roughly $n \approx (1.96+0.84)^2 \cdot 2p(1-p)/0.03^2 \approx 2{,}570$ scored cases per period, so a 200-case golden set cannot adjudicate a 3-point claim — it can only detect collapses.

**Hypothetical sensitivity (illustrative numbers only).** Suppose easy queries score 90% and hard queries 60%, unchanged all month, but a new customer cohort shifts mix from 80/20 to 60/40 easy/hard. Overall quality falls from $0.8(0.90)+0.2(0.60)=84\%$ to $0.6(0.90)+0.4(0.60)=78\%$ — a headline "6-point regression" with zero model change, and rolling back the model would fix nothing. Now the decision economics: say a real regression costs a hypothetical ₹40,000/day in rework, a two-engineer-day investigation costs ₹60,000, and a premature rollback costs ₹1,50,000 in lost improvements plus re-validation. Investigation breaks even if the probability of a real, fixable regression exceeds $60{,}000/(40{,}000 \times \text{days saved})$; if it saves five days of damage, any probability above 30% justifies investigating before acting. Conversely, rollback-first only wins when the suspected change is cheaply reversible and the within-segment term, not mix, is doing the damage.

Edge cases interviewers probe: "The vendor silently updated the model alias" — pin dated model versions and log the served version per request so this is checkable in minutes. "Scores fell only for one language" — suspect tokenizer, translation layer, or a localised document set, and slice before theorising. "Users say it's worse but metrics are flat" — sample the actual complained-about sessions; salience bias is real, but so are unmeasured slices like tone or refusal rate. "Quality fell the day we refreshed the index" — diff document counts and permissions; a deduplication bug can halve retrieval recall while generation looks identical. "Can we just add more few-shot examples?" — not until you know which term in the decomposition moved; otherwise you are treating a mix shift with prompt surgery.

Decision rules: if the mix term explains over half of $\Delta Q$, fix onboarding, routing, or expectations — do not roll back. If a within-segment drop exceeds twice its standard error on a paired replay, bisect versions in the window before changing prompts. If the golden set is under ~1,000 cases, report confidence intervals and refuse to call sub-3-point moves regressions. If a change cannot be replayed (no logged prompt/index version), treat that observability gap as the first bug to fix. If complaints cluster in one cohort while aggregate quality holds, staff that slice's review queue and communicate segment-level numbers to the customer within one business day. Whatever the verdict, close the loop in writing: which term moved, what evidence settled it, and which alert would have caught it a week earlier, so the next report starts from instrumentation rather than anecdote.

### Sources

- OpenAI, evaluation guide: https://platform.openai.com/docs/guides/evals
- Liang et al., Holistic Evaluation of Language Models (arXiv:2211.09110): https://arxiv.org/abs/2211.09110

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

separate model, data, prompt, traffic-mix and perception

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Data: source docs changed/stale/duplicated? Permissions changed? Upstream API/schema drift? Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around separate model, data, prompt, traffic-mix and perception: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Reproduce: golden set scores now vs baseline; check model/prompt/index version changes in the window. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to separate model, data, prompt, traffic-mix and perception; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where separate model, data, prompt, traffic-mix and perception needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Model is 'getting worse' — investigate”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is separate model, data, prompt, traffic-mix and perception. I would start by reproduce: golden set scores now vs baseline; check model/prompt/index version changes in the window. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

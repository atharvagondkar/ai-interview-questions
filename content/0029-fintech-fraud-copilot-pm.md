---
title: Fintech fraud copilot (PM)
group: AI Product Manager
order: 29
---
# Fintech fraud copilot (PM)

> Category: Fintech / agents · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design an AI copilot for fraud analysts at a payments company. Workflow, metrics, and what the AI must never do alone.

## Solution

### Points

- Workflow: case summarisation, evidence gathering across systems, draft disposition with citations to transactions/rules.
- Metrics: analyst handle time, precision/recall of dispositions, overturn rate on appeal; guardrail: false-positive customer harm.
- Never alone: account freezes, SAR/regulatory filings, customer communications — human signs, AI drafts; full audit trail.
- Data: PII minimisation, access per case assignment, model access logged; evals on historical adjudicated cases.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Fintech fraud copilot (PM)”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — analyst leverage with audit-grade accountability — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Fraud case -> [Copilot: summarise + gather evidence
               across systems, per-case access]
                        |
                        v
              Draft disposition + citations
              (transactions / rules)
                        |
                        v
              Analyst decides and signs
              Never AI alone: freezes, SAR filings,
              customer communications
Metrics: handle time, precision/recall, overturn rate
Guardrail: false-positive customer harm; full audit
```

## Deep dive — derivations, edge cases and decision rules

A fraud copilot operates where base rates are brutal and both error directions injure someone: missed fraud loses money and invites regulatory scrutiny, while false positives freeze innocent customers, often those least able to absorb a blocked salary or rent payment. Analyst leverage is therefore not simply cases per hour; it is decision quality per hour under audit. The copilot earns its place by assembling evidence across systems, summarising timelines and drafting dispositions with citations to transactions and rules, so the analyst spends judgement on the genuinely ambiguous minority. Anything irreversible or externally accountable — account freezes, regulatory filings, customer communications — stays human-signed, with the model drafting and the audit trail recording what evidence was shown, what the model suggested and what the human decided.

Decision quality can be framed through precision, recall and cost-weighted error:

$$\text{Cost} = FN \times C_{\text{fraud loss}} + FP \times C_{\text{customer harm}} + N \times C_{\text{review}}$$

where $FN$ and $FP$ are false negatives and positives at the operating threshold. Because fraud prevalence is low, even strong classifiers produce many false positives per true catch, which is why alert precision and analyst overturn rate matter as much as recall. The copilot shifts the frontier only if it improves evidence quality enough that analysts resolve borderline cases faster without rubber-stamping; measuring agreement rate alone is dangerous, since a persuasive draft can raise agreement while lowering independent judgement, a failure mode sometimes called automation bias.

Hypothetical sensitivity example: $20{,}000$ alerts monthly, $4\%$ truly fraudulent, so $800$ fraud and $19{,}200$ legitimate. Analysts alone take $18$ minutes per case: $6{,}000$ hours monthly. With copilot evidence packs, handle time falls to $11$ minutes: about $3{,}667$ hours, saving $2{,}333$ hours at $\$35$ loaded cost, roughly $\$81{,}667$ monthly. Suppose disposition quality is unchanged except false-positive freezes rise from $1.0\%$ to $1.3\%$ of legitimate alerts because drafts sound confident: extra $0.003 \times 19{,}200 \approx 58$ wrongful freezes monthly. If each costs $\$400$ in remediation, compensation and churn, that is $\$23{,}040$, still net positive but concentrated harm. Break-even wrongful-freeze increase is $81{,}667/(19{,}200 \times 400)\approx1.06$ percentage points; beyond that, speed destroys value. Sensitivity: if fraud loss per missed case is $\$2{,}000$ and copilot summaries cause analysts to miss just $0.5\%$ more of the $800$ fraud cases, four extra misses cost $\$8{,}000$ — small in aggregate, which is exactly why slice-level monitoring by fraud typology matters more than totals.

Edge cases interviewers probe: prompt injection planted in a transaction memo or merchant name instructing the copilot to clear the case; retrieved evidence must be treated as untrusted data, with tool permissions scoped per case assignment. PII minimisation conflicts with evidence completeness, so access should be just-in-time, logged and masked by default. Historical adjudicated cases used for evaluation encode past analyst bias, so overturn-on-appeal and demographic slice audits must accompany accuracy. A model that cannot cite the transaction or rule behind a claim should not be allowed to assert it in a draft disposition.

Decision rules: if a draft lacks citations, then it cannot be submitted; if overturn rate on appeal rises for copilot-assisted cases, then autonomy and draft assertiveness shrink; if handle time falls but independent-check behaviour disappears in QA sampling, then insert forced evidence review before disposition. The copilot never freezes, files or messages a customer alone, at any accuracy level, because accountability is a design constraint rather than a performance threshold.

Analyst experience design decides whether the copilot helps or merely accelerates: evidence should be ordered by diagnostic value, uncertainty should be visible rather than smoothed into fluent prose, and disagreeing with the draft should be one click with a reason code that feeds evaluation. Track reason-code distribution weekly; a rise in "evidence incomplete" points at data integration, while "draft overconfident" points at generation policy. Without that feedback taxonomy, you cannot tell which investment — data, model or interface — buys the next improvement.

### Sources

- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- FATF official site: https://www.fatf-gafi.org/

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

analyst leverage with audit-grade accountability

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Never alone: account freezes, SAR/regulatory filings, customer communications — human signs, AI drafts; full audit trail. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around analyst leverage with audit-grade accountability: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Workflow: case summarisation, evidence gathering across systems, draft disposition with citations to transactions/rules. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to analyst leverage with audit-grade accountability; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove analyst leverage with audit-grade accountability, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Fintech fraud copilot (PM)”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is analyst leverage with audit-grade accountability. I would start by workflow: case summarisation, evidence gathering across systems, draft disposition with citations to transactions/rules. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

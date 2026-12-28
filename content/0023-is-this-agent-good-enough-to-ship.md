---
title: Is this agent good enough to ship?
group: AI Product Manager
order: 23
---
# Is this agent good enough to ship?

> Category: Agents / launch · Difficulty: very hard · Company: Scale AI · Status: single report · Sourcename: InterviewBee — agentic AI PM reported questions

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your support agent scores 95% on the internal test set and eng wants to launch next week. What do you need to see, what makes you say no, and how do you launch?

## Solution

### Points

- Slice the 95%: by intent, stakes, language, customer tier; the failing 5% may concentrate in refunds/complaints — the expensive tail.
- Test-set validity: real ticket distribution? Leakage? Adversarial/policy cases? Human-graded or model-graded with calibration?
- Launch design: shadow mode → draft-only with human send → auto for low-stakes intents; approval and escalation paths; kill switch.
- Say-no criteria pre-committed: policy-violation rate, wrong-refund rate, CSAT guardrail; staged exposure with daily failure review.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Is this agent good enough to ship?”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — 95% average hides the 5% that refunds wrongly — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
95% internal score -> slice by intent x stakes x language
        |              x customer tier (find the failing 5%)
        v
Test validity: real distribution? leakage? adversarial?
        |
        v
Shadow mode -> draft-only, human sends
            -> auto only for low-stakes intents
        |
        v
Daily failure review; kill switch ready
Say no if: policy violations, wrong refunds, CSAT breach
```

## Deep dive — derivations, edge cases and decision rules

A headline $95\%$ is meaningless until you know the denominator, the grading rubric and the cost asymmetry inside the failing $5\%$. Support errors are not exchangeable: a slightly terse password-reset answer and an incorrect refund promise differ by orders of magnitude in money, policy exposure and customer trust. So the first derivation is expected loss per ticket, decomposed by intent slice, rather than accuracy averaged over intents. The second is test-set validity: if internal cases were written by the same team that wrote prompts, graded by a model tuned to agree, or leaked into training examples, the $95\%$ estimates familiarity, not production performance. Real ticket distribution, adversarial policy probes and human grading with inter-rater agreement are what convert a demo number into a launch argument.

Expected loss per autonomous ticket is

$$L = \sum_i w_i \left[(1-a_i) c_i\right] + c_{\text{serve}}$$

where $w_i$ is share of intent $i$, $a_i$ is accuracy on that intent and $c_i$ is cost of an error there, including refunds, escalations, churn and compliance review. Launch is justified slice by slice when $L$ beats the human or draft-only baseline for that slice, not when the blended average looks impressive. This also dictates sequencing: password resets and order status may automate early, while refunds, account closure and vulnerability disclosures stay draft-only until their slice-level loss clears a stricter bar.

Hypothetical sensitivity example: $100{,}000$ tickets monthly; $80\%$ are low-stakes with $98\%$ accuracy and $\$2$ error cost, $15\%$ are billing with $90\%$ accuracy and $\$25$ error cost, $5\%$ are refunds/complaints with $78\%$ accuracy and $\$120$ error cost. Blended accuracy is $0.8(98)+0.15(90)+0.05(78)=78.4+13.5+3.9=95.8\%$, matching the headline. Expected monthly error cost is $80{,}000(0.02)(2)+15{,}000(0.10)(25)+5{,}000(0.22)(120)=3{,}200+37{,}500+132{,}000=\$172{,}700$, dominated by the smallest slice. If human handling costs $\$6$ per ticket, full automation saves $\$600{,}000$ gross but the refund slice alone burns $\$132{,}000$; automating only low-stakes saves $80{,}000 \times 6 - 3{,}200 = \$476{,}800$ with minimal risk. Break-even refund accuracy for automation versus $\$6$ human cost is $1-a < 6/120$, i.e. $a>95\%$ on that slice — far from $78\%$. Sensitivity: halving refund error cost to $\$60$ still requires $a>90\%$, so sequencing, not optimism, is the answer.

Edge cases interviewers probe: prompt injection inside a customer ticket instructing the agent to issue credit; tool permissions and approval limits must make that structurally impossible, not merely unlikely. A customer in distress or a legal threat needs immediate human routing regardless of intent confidence. Model-graded evals need calibration against human labels per slice, because a judge sharing the agent's blind spots certifies its own errors. Asked what makes you say no next week, answer with pre-committed thresholds: policy-violation rate, wrong-refund rate, CSAT floor and escalation latency.

Decision rules: if a slice's expected loss exceeds human handling, then it stays draft-only; if grading is not human-calibrated, then the $95\%$ cannot support launch; if shadow-mode disagreement with human agents concentrates in one intent, then that intent is excluded from autonomy. Expand autonomy only when a slice clears its bar on live traffic for a sustained window, with a kill switch rehearsed before it is needed.

Shadow mode deserves emphasis because it resolves the argument between the test set and production without exposing customers: run the agent on live tickets, compare its proposed actions with human resolutions, and grade disagreements by slice for at least one full weekly cycle including weekends and peak campaigns. Disagreement is not automatically agent error — humans are inconsistent too — so adjudicate a sample to estimate who was right. That adjudicated disagreement rate, by intent, is the launch evidence a sceptical executive should actually be shown.

### Sources

- MT-Bench and LLM-as-judge paper: https://arxiv.org/abs/2307.03172
- OWASP Top 10 for LLM Applications: https://owasp.org/projects/top-10-for-large-language-model-applications?tab=example

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

95% average hides the 5% that refunds wrongly

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Launch design: shadow mode → draft-only with human send → auto for low-stakes intents; approval and escalation paths; kill switch. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around 95% average hides the 5% that refunds wrongly: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Slice the 95%: by intent, stakes, language, customer tier; the failing 5% may concentrate in refunds/complaints — the expensive tail. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to 95% average hides the 5% that refunds wrongly; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Test-set validity: real ticket distribution? Leakage? Adversarial/policy cases? Human-graded or model-graded with calibration? Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove 95% average hides the 5% that refunds wrongly, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Is this agent good enough to ship?”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is 95% average hides the 5% that refunds wrongly. I would start by slice the 95%: by intent, stakes, language, customer tier; the failing 5% may concentrate in refunds/complaints — the expensive tail. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

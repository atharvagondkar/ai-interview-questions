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

---
title: Tell me about a failed project
group: AI Product Manager
order: 22
---
# Tell me about a failed project

> Category: Behavioural · Difficulty: medium · Company: Reported across many loops · Status: multi-source reported · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Tell me about a project that failed or a mistake you made. What happened, what was your role, what changed after?

## Solution

### Points

- Pick a real failure with stakes; state your specific decision/error early — no humble-brag disguised failure.
- Structure: context → your call → evidence it was wrong → what you did when you knew → outcome.
- Changed behaviour: a concrete process/habit that exists today because of it, with a later example of using it.
- Credit others, own your part; interviewers score self-awareness and learning velocity.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Tell me about a failed project”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — ownership, specifics, changed behaviour — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Deep dive — derivations, edge cases and decision rules

Interviewers scoring a failure story are running a causal-attribution test: can you separate your decision from luck, teammates and hindsight, and did the experience change a behaviour that is observable today. Weak stories fail in predictable ways — the failure was secretly a success, the cause was entirely another team, or the lesson is a platitude like "communicate more" with no mechanism. Strong stories name the decision you owned, the information available at the time, the signal you discounted, the moment evidence became undeniable, and the concrete habit, checklist or metric that now exists because of it. The changed behaviour is the payload; without it, the story is confession without learning velocity.

A useful decomposition for preparing the story is expected value at decision time versus realised outcome:

$$EV_{\text{then}} = \sum_j p_j V_j - C, \qquad \text{regret} = V_{\text{best alternative}} - V_{\text{realised}}$$

A good decision can still fail when a low-probability branch lands, and a sloppy decision can succeed by luck. Saying which case yours was demonstrates calibration: if your $p_j$ estimates were invented rather than measured, own that; if you ignored a base rate or a dissenting engineer, name the discounting mechanism. Interviewers probe exactly there, because PM work is repeated betting under uncertainty and they want to know whether your updating rule improved or whether you merely felt bad afterwards.

Hypothetical sensitivity example, as a template for quantifying a launch failure: you shipped to $50{,}000$ users expecting conversion lift of $2$ percentage points on a $10\%$ baseline, worth $50{,}000 \times 0.02 = 1{,}000$ extra conversions monthly at $\$30$ margin, or $\$30{,}000$ monthly. Actual lift was $-0.5$ points because onboarding friction you had flagged as minor dominated, costing $250$ conversions or $\$7{,}500$ monthly, plus $\$40{,}000$ in support and rollback effort. Break-even lift needed to cover one-off costs over six months was $40{,}000/(6 \times 50{,}000 \times 30) \approx 0.44$ percentage points, so even a small positive result would have paid back; the error was not ambition but skipping a staged rollout that would have revealed friction at $5\%$ exposure for roughly one-twentieth of the harm. Sensitivity: if margin were $\$5$ not $\$30$, break-even lift rises to $2.67$ points and the original bet was never justified, changing the lesson from execution to sizing.

Edge cases: a failure involving a manager's directive requires owning your escalation quality without disparaging them. A failure with customer harm requires describing remedy and disclosure, not only internal learning. If asked for a second failure, have one from a different category — analytical, interpersonal, technical — to show range rather than one rehearsed anecdote. If the interviewer presses on what you would do identically again, answer precisely; total self-flagellation reads as performance, while defending the reasonable parts shows judgement.

Decision rules for telling it: if you cannot state your specific decision in one sentence, then choose a different story; if the lesson has no present-day artefact, then keep digging until it does; if numbers are reconstructed, then label them approximate rather than inventing precision. End on the later occasion where the new habit changed an outcome, because that closes the loop from failure to current operating system.

Prepare the numbers before the interview, but present them as ranges with sources you can explain — ticket volumes, conversion baselines, weeks of delay — rather than false-precision figures nobody could remember. If you genuinely do not know a number, say what you measured instead and what you would instrument now. Interviewers forgive missing decimals; they do not forgive invented certainty, because the same habit in the role produces roadmaps built on numbers nobody checked. Specificity about mechanism matters more than specificity about digits.

### Sources

- Google SRE postmortem culture: https://sre.google/sre-book/postmortem-culture/
- Google re:Work team effectiveness guide: https://rework.withgoogle.com/guides/understanding-team-effectiveness/steps/introduction/

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

ownership, specifics, changed behaviour

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Changed behaviour: a concrete process/habit that exists today because of it, with a later example of using it. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around ownership, specifics, changed behaviour: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Pick a real failure with stakes; state your specific decision/error early — no humble-brag disguised failure. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to ownership, specifics, changed behaviour; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove ownership, specifics, changed behaviour, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Tell me about a failed project”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is ownership, specifics, changed behaviour. I would start by pick a real failure with stakes; state your specific decision/error early — no humble-brag disguised failure. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

---
title: Launching a model rollout
group: AI Product Manager
order: 18
---
# Launching a model rollout

> Category: Launch / execution · Difficulty: hard · Company: Not named in source · Status: single report · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Plan the rollout of a new model version to millions of users: staging, evals, comms, rollback.

## Solution

### Points

- Stages: internal dogfood → 1% → 10% → 50% → 100%, each gated on quality/safety/latency/cost dashboards with named owners.
- Shadow/canary: compare new vs old on live traffic slices; watch tail behaviour (refusals, sycophancy, formatting breaks), not averages.
- Comms: changelog for developers, behaviour-change notes, deprecation window for old version; support macros ready.
- Rollback: one-click revert, criteria written before launch (e.g. confident-wrong rate +X% on golden slice), incident commander named.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Launching a model rollout”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — staged exposure with pre-committed rollback — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Dogfood -> 1% -> 10% -> 50% -> 100%
   |        each stage gated, named owners
   v
Shadow/canary: new vs old on live slices
  watch tails: refusals, sycophancy, formatting breaks
   |
   +--> Quality / safety / latency / cost dashboards
   |
   v
Comms: changelog, behaviour notes, deprecation window
Rollback: one-click revert, criteria written pre-launch
```

## Deep dive — derivations, edge cases and decision rules

A model rollout is a sequential hypothesis test under asymmetric loss: shipping a regression to everyone is far costlier than delaying a gain by a week, so exposure should grow only as fast as evidence shrinks uncertainty about tail behaviour. Averages hide the failures that matter because a new checkpoint can improve mean helpfulness while doubling over-refusals in one language, breaking JSON output for developers, or becoming sycophantic under leading questions. Hence each stage is gated on slice-level guardrails, and the stage sizes are chosen from detection power, not from round numbers alone. For a binary harm with baseline rate $p$, the standard error after $n$ sampled sessions is roughly $\sqrt{p(1-p)/n}$, so rare harms need either large canaries, targeted traffic oversampling, or offline adversarial sets before broad exposure.

The gate can be written as a compound condition rather than a vibe:

$$\text{advance} \iff \Delta q_{\text{slice}} > -\epsilon_q \ \forall \text{ slices, and } \Delta h < \epsilon_h, \text{ and } L_{95} < L_{\max}, \text{ and } C < C_{\max}$$

where $\Delta q$ is quality change per slice, $\Delta h$ is change in a harm or confident-wrong rate, $L_{95}$ is tail latency and $C$ is cost per successful session. Pre-committing $\epsilon$ values before launch converts the rollback debate from status politics into arithmetic, and naming an incident commander prevents the common failure where everyone watches a dashboard and nobody owns the revert.

Hypothetical sensitivity example: baseline confident-wrong rate is $p=0.4\%$ and you must detect a rise to $0.6\%$, an absolute $\Delta=0.2$ percentage points. With $n=50{,}000$ canary sessions per arm, standard error per arm is $\sqrt{0.004 \times 0.996/50{,}000}\approx0.028$ percentage points, so the difference standard error is about $0.04$ points and a $0.2$-point rise is roughly five standard errors: clearly detectable. At only $n=2{,}000$ per arm, difference standard error grows to about $0.2$ points, so the same regression is statistically invisible. Break-even canary size for a two-standard-error signal is near $n\approx 2p(1-p)/(\Delta/2)^2 = 2(0.003984)/0.000001 \approx 7{,}968$ sessions per arm. Sensitivity: halving the harm you care about quadruples required traffic, which is why a 1% stage may suffice for latency yet be useless for rare safety regressions unless risky slices are deliberately oversampled.

Edge cases: developers pinned to old behaviour need a deprecation window and versioned endpoints, because silent behaviour change breaks downstream parsers even when chat quality improves. Rollback itself can harm users mid-conversation if context, memory or tool schemas differ between versions, so state compatibility must be tested, not assumed. Interviewers may ask about a metric improving while complaints spike; the strong answer treats complaints as a biased but high-signal slice, samples them for grading, and checks whether a small cohort bears concentrated harm. Another probe is launch during a competitor announcement: pre-committed gates are precisely what stop schedule pressure becoming quality debt.

Decision rules: if any protected slice breaches its $\epsilon$ for two consecutive measurement windows, then halt advancement automatically; if a harm is irreversible or externally visible, then roll back first and diagnose second; if evidence is underpowered for the harm threshold, then extend the canary or oversample rather than declaring safety. If cost per successful session rises above budget while quality is flat, then route traffic back or shrink the model, because a rollout that wins benchmarks and loses margin is not a launch success.

Comms deserve the same rigour as dashboards, because surprise is itself a regression for developers and power users. Publish behaviour-change notes with concrete before-and-after examples, known limitations and the exact deprecation date for the previous version, and staff support with macros for the top predicted complaint classes before the first percentage point of traffic moves. If support contacts per thousand sessions spike in a class you predicted, that is confirmation your slice model works; if they spike elsewhere, treat it as an unmodelled slice and pause.

### Sources

- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- Google SRE book on monitoring: https://sre.google/sre-book/monitoring-distributed-systems/

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

staged exposure with pre-committed rollback

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around staged exposure with pre-committed rollback: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Stages: internal dogfood → 1% → 10% → 50% → 100%, each gated on quality/safety/latency/cost dashboards with named owners. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to staged exposure with pre-committed rollback; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Shadow/canary: compare new vs old on live traffic slices; watch tail behaviour (refusals, sycophancy, formatting breaks), not averages. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Comms: changelog for developers, behaviour-change notes, deprecation window for old version; support macros ready. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove staged exposure with pre-committed rollback, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Launching a model rollout”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is staged exposure with pre-committed rollback. I would start by stages: internal dogfood → 1% → 10% → 50% → 100%, each gated on quality/safety/latency/cost dashboards with named owners. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

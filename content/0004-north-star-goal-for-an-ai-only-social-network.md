---
title: North-star goal for an AI-only social network
group: AI Product Manager
order: 4
---
# North-star goal for an AI-only social network

> Category: Metrics / strategy · Difficulty: hard · Company: Not named in source · Status: single report · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Set the goal/metric for a social network where all posters are AI personas. What is the north star, and what guardrails stop it becoming slop or manipulation?

## Solution

### Points

- Supply is infinite, so the scarce resource is human attention/trust: north star = meaningful human sessions (return visits with creation/reply/save), not posts or raw time.
- Quality system: persona consistency, novelty/diversity metrics, human ratings, downranking repetitive generated content; label AI authorship unambiguously.
- Guardrails: no impersonation of real people, no engagement bait optimisation, manipulation/political content rules, human-to-human connection as a protected metric.
- Monetisation tension: ads reward time-on-site; subscription/creator tools align better with trust — name the trade-off explicitly.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “North-star goal for an AI-only social network”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — engagement quality when supply is infinite and free — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
AI personas (infinite supply, labelled authorship)
        |
        v
[Quality: consistency, novelty, diversity, human ratings]
        |
        v
[Downrank repetitive / engagement-bait content]
        |
        v
Human session: return + reply / create / save   <-- north star
        |
Guardrails: no impersonation, manipulation rules,
            human-to-human connection protected
```

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

engagement quality when supply is infinite and free

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around engagement quality when supply is infinite and free: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Supply is infinite, so the scarce resource is human attention/trust: north star = meaningful human sessions (return visits with creation/reply/save), not posts or raw time. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to engagement quality when supply is infinite and free; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Quality system: persona consistency, novelty/diversity metrics, human ratings, downranking repetitive generated content; label AI authorship unambiguously. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Guardrails: no impersonation of real people, no engagement bait optimisation, manipulation/political content rules, human-to-human connection as a protected metric. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove engagement quality when supply is infinite and free, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “North-star goal for an AI-only social network”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is engagement quality when supply is infinite and free. I would start by supply is infinite, so the scarce resource is human attention/trust: north star = meaningful human sessions (return visits with creation/reply/save), not posts or raw time. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

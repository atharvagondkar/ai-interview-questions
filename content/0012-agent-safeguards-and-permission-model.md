---
title: Agent safeguards and permission model
group: AI Product Manager
order: 12
---
# Agent safeguards and permission model

> Category: Agents / safety · Difficulty: very hard · Company: OpenAI / Amazon / Meta / Google / Netflix / Stripe (reported across) · Status: multi-source reported · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design safeguards for an AI agent that acts on a user's behalf — booking, emailing, purchasing. Define its permission and control model.

## Solution

### Points

- Classify actions by reversibility × blast radius: read-only auto; reversible writes auto with undo; irreversible/money/external-comms need approval until trust is earned.
- Permission model: scoped, time-boxed grants (this merchant, up to ₹X, this week), least-privilege tools, step-up confirmation for anomalies.
- Audit & recovery: full action log user can inspect, one-tap undo/revoke, kill switch, simulation/preview before consequential actions.
- Eval & monitoring: policy-violation rate, approval fatigue (rubber-stamping), near-miss review; autonomy expands only on evidence per action class.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Agent safeguards and permission model”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — autonomy earned per action type, bounded by reversibility and blast radius — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical: agent books travel. Auto-search and hold (reversible) → confirm before payment >₹5,000 → never change beneficiary details without step-up auth. Approval rate target <20% of actions or users stop reading.

## Diagram

```text
Agent action request (book / email / purchase)
        |
        v
Classify: reversibility x blast radius
   |              |                    |
   v              v                    v
Read-only    Reversible write    Irreversible / money /
auto         auto + undo         external comms: approval
        |
        v
Scoped, time-boxed grant (merchant, up to limit, expiry)
        |
        v
Preview -> act -> audit log -> undo / revoke / kill switch
```

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

autonomy earned per action type, bounded by reversibility and blast radius

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Classify actions by reversibility × blast radius: read-only auto; reversible writes auto with undo; irreversible/money/external-comms need approval until trust is earned. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to autonomy earned per action type, bounded by reversibility and blast radius; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Permission model: scoped, time-boxed grants (this merchant, up to ₹X, this week), least-privilege tools, step-up confirmation for anomalies. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Audit & recovery: full action log user can inspect, one-tap undo/revoke, kill switch, simulation/preview before consequential actions. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove autonomy earned per action type, bounded by reversibility and blast radius, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Agent safeguards and permission model”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is autonomy earned per action type, bounded by reversibility and blast radius. I would start by classify actions by reversibility × blast radius: read-only auto; reversible writes auto with undo; irreversible/money/external-comms need approval until trust is earned. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

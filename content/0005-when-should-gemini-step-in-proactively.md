---
title: When should Gemini step in proactively?
group: AI Product Manager
order: 5
---
# When should Gemini step in proactively?

> Category: Product sense / agents · Difficulty: hard · Company: Google · Status: single report · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

How should an assistant like Gemini decide when to step in proactively vs stay silent? Design the policy, signals and user controls.

## Solution

### Points

- Frame as expected value: P(helpful) × value − interruption cost; threshold varies by context (driving, meeting, idle) and reversibility of the action.
- Signals: calendar/location/task state, user history of accepting/dismissing, confidence, time sensitivity; learn per-user thresholds from dismissals.
- Controls: proactivity dial per surface, quiet contexts, 'why am I seeing this', one-tap snooze/never — dismissal must be cheaper than annoyance.
- Eval: precision of interventions (accepted/useful rate) as primary, recall second; a proactive system with low precision gets muted and dies.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “When should Gemini step in proactively?”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — proactivity threshold: value of interruption vs annoyance cost — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Signals: calendar / location / task / time sensitivity
        |
        v
P(helpful) x value  -  interruption cost  >  threshold?
        | no                         | yes
        v                            v
   Stay silent              [Proactive intervention]
                                     |
              accept / dismiss / snooze / never
                                     |
              Per-user threshold + proactivity dial
Primary eval: intervention precision (useful rate)
```

## Deep dive — derivations, edge cases and decision rules

Proactivity is a sequential decision under uncertainty, and silence must be priced as a real action with zero interruption cost. For a candidate intervention, let $p$ be the probability it is genuinely useful now, $v$ the value if useful, $c$ the interruption cost if not, and $d$ the decay cost of waiting (a missed train is not the same as a missed trivia suggestion). Intervene only when

$$
p\,v - (1-p)c > \max(0,\ \text{value of waiting})
\qquad\Longleftrightarrow\qquad
p > \frac{c}{v+c}\ \text{(when waiting is free)}
$$

The threshold $p^*=c/(v+c)$ is the whole policy in miniature. A silent card on a lock screen has low $c$, so a modest $p$ suffices; a voice interruption in a meeting has high $c$, so only near-certain, time-critical help clears the bar. Driving inverts part of this: $v$ for a reroute is high, but $c$ for a complex spoken explanation is also high, so the correct intervention is short, glanceable or deferred — modality is part of the threshold, not a presentation detail afterwards.

Estimating $p$ requires calibrated signals, not vibes: calendar state, location and motion, whether the user is mid-conversation, recent dismissal history for this intervention class, and the model's own uncertainty about the underlying fact. Dismissals are labels, but biased ones — users dismiss good suggestions at bad moments — so log context with the dismissal and learn per-context thresholds. Also budget interruptions: the fifth helpful nudge today is not five times as welcome, because attention cost is convex in frequency. A daily interruption budget by surface forces the system to spend its nudges on the highest expected-value moments.

**Hypothetical sensitivity example.** Hypothetically, a “leave now for your flight” alert has $v=₹4{,}000$ in avoided rebooking and stress, $c=₹60$ if unnecessary, so $p^*=60/4060\approx1.5\%$: alert on weak evidence. A shopping suggestion with $v=₹80$, $c=₹120$ in annoyance and trust erosion needs $p>60\%$. Suppose the system sends 10 suggestions weekly per user at average $p=0.35$, $v=₹150$, $c=₹100$: expected net is $10\times(0.35\times150-0.65\times100)=10\times(-12.5)=-₹125$ weekly — value-destroying despite “35% acceptance”. Raising precision to $p=0.55$ by sending only the best 5 gives $5\times(82.5-45)=+₹187.5$. Break-even precision at these values is $100/250=40\%$; below it, every extra intervention is a withdrawal from trust. Sensitivity: if $c$ doubles in meetings, $p^*$ rises from 40% to about 57%, so the same suggestion must be suppressed or queued.

Edge probes: “It reminded me about a surprise party in front of the guest.” Context includes who else can hear or see the surface; shared-screen and speaker contexts need a privacy multiplier on $c$, effectively a near-veto for personal content. “User never dismisses, just mutes.” Mute/opt-out is the terminal metric; precision among remaining users is survivorship bias. “Emergencies?” Safety-critical alerts bypass the budget but need a narrow, audited definition or every growth team will label its nudge urgent. “Why did I get this?” Show the triggering signal in plain language and offer “less like this”, “never in meetings”, and “snooze today” as distinct controls, because they teach different parameters.

Decision rules: if precision for an intervention class is below its $p^*$ for two consecutive weeks, then raise its threshold or retire it, do not compensate with more volume. If dismissals cluster in a context, then that context gets a higher $c$ automatically. If an action is irreversible (sending, paying, deleting), then proactivity may propose but never execute without confirmation. If the user sets a quiet context, then only pre-declared safety alerts may break it. If you cannot explain the trigger, then do not interrupt — unexplained proactivity reads as surveillance.

### Sources

- Allocating user attention in proactive LLM agents: https://arxiv.org/html/2610.24411
- Interruption as negative help in proactive assistance: https://arxiv.org/abs/2612.12824

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

proactivity threshold: value of interruption vs annoyance cost

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Frame as expected value: P(helpful) × value − interruption cost; threshold varies by context (driving, meeting, idle) and reversibility of the action. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to proactivity threshold: value of interruption vs annoyance cost; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Signals: calendar/location/task state, user history of accepting/dismissing, confidence, time sensitivity; learn per-user thresholds from dismissals. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Controls: proactivity dial per surface, quiet contexts, 'why am I seeing this', one-tap snooze/never — dismissal must be cheaper than annoyance. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove proactivity threshold: value of interruption vs annoyance cost, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “When should Gemini step in proactively?”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is proactivity threshold: value of interruption vs annoyance cost. I would start by frame as expected value: P(helpful) × value − interruption cost; threshold varies by context (driving, meeting, idle) and reversibility of the action. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

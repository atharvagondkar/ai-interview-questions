---
title: Voice agent product metrics
group: AI Product Manager
order: 26
---
# Voice agent product metrics

> Category: Voice / metrics · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You own a voice AI agent for customer calls. Define success metrics, quality bar and the human-handoff design.

## Solution

### Points

- Primary: resolution rate without human, CSAT, cost per resolved call; guardrails: complaint rate, repeat-call rate within 7 days.
- Latency budget: response gap users tolerate (~<800ms feels natural); barge-in, interruption handling, accent/language coverage slices.
- Handoff: warm transfer with transcript+summary, never make user repeat; handoff rate by intent is a quality signal, not failure.
- Evals: call recordings sampled + graded weekly; synthetic callers for regression; disclosure that it is AI where required.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Voice agent product metrics”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — voice = latency + trust + resolution, in that order — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Caller -> [Voice agent] -> resolution without human?
              |                    |
              |                    v
              |             CSAT, cost/resolved call
              v
   Latency: response gap ~<800ms, barge-in handled
   Slices: accent / language / intent
              |
              v
   Warm handoff: transcript + summary, no repeating
Guardrails: complaints, repeat calls within 7 days
```

## Deep dive — derivations, edge cases and decision rules

Voice metrics fail when teams import chat metrics into a medium where time, interruption and trust dominate. A caller cannot skim, scroll back or quietly retry; silence feels like failure, talking over the agent feels like rudeness, and repeating information after handoff feels like the company was not listening. Resolution rate therefore has to be decomposed into containment quality: a call deflected to a dead end is not resolved, and a warm handoff that solves the problem may be better product than forced automation. Latency is a quality metric, not an engineering vanity number, because response gaps beyond natural turn-taking ranges change caller behaviour — they repeat themselves, interrupt, or hang up — which then corrupts transcripts and downstream intent classification.

A defensible primary metric is cost per genuinely resolved contact, with resolution verified by no repeat contact for the same issue within a window:

$$\text{CPRC} = \frac{C_{\text{telephony}} + C_{\text{ASR/TTS}} + C_{\text{LLM}} + C_{\text{handoff labour}} + C_{\text{repeat contacts}}}{N_{\text{resolved, no repeat in 7 days}}}$$

Guardrails sit beside it: complaint rate, abandonment, CSAT by language and accent slice, disclosure compliance, and handoff rate by intent. Latency should be reported as a distribution of end-of-speech to start-of-response gaps, with the tail that callers actually feel, because a good mean can hide a miserable $p95$ on complex intents. Barge-in success — stopping promptly when interrupted — belongs in the same dashboard, since an agent that talks through corrections trains callers to shout or disengage.

Hypothetical sensitivity example: $200{,}000$ calls monthly. Human handling costs $\$7.50$ per call. The voice agent fully resolves $55\%$ at $\$0.90$ serving cost, hands off $35\%$ after $3$ minutes (agent cost $\$0.45$ plus human $\$5.50$), and $10\%$ abandon or repeat, costing $\$0.60$ plus a later $\$7.50$ human call. Expected cost per initial call is $0.55(0.90)+0.35(5.95)+0.10(8.10)=0.495+2.0825+0.81\approx\$3.39$, saving about $\$4.11$ per call or $\$822{,}000$ monthly before platform costs. Break-even resolution: holding handoff and repeat mix proportional, savings vanish only if agent serving cost rises implausibly, so the binding constraint is quality, not cost. Sensitivity: if repeat rate doubles to $20\%$ by stealing from resolution ($45\%$ resolved), cost becomes $0.45(0.90)+0.35(5.95)+0.20(8.10)=0.405+2.0825+1.62\approx\$4.11$ and, more importantly, caller trust erodes — repeat-contact rate is the early-warning metric that containment theatre cannot fake.

Edge cases interviewers probe: accented speech, code-switching and noisy environments must be sliced, because average word-error rate hides exactly the callers most likely to be failed and least likely to complain through official channels. Payment or identity verification over voice raises recording, consent and fraud issues, including voice cloning, so authentication design cannot be an afterthought. Vulnerable callers — bereavement, financial distress, medical urgency — need fast human paths even when the agent could technically continue. Synthetic callers are useful for regression, but they share the design team's assumptions; sampled real calls graded weekly remain the ground truth.

Decision rules: if repeat-contact rate rises while containment rises, then containment is being gamed and autonomy shrinks; if $p95$ response gap breaches the naturalness budget on an intent, then that intent is not launch-ready regardless of resolution; if handoff requires the caller to repeat information, then the handoff design fails its core promise. Expand intents only when resolution, CSAT and complaint guardrails hold per language slice, not merely in aggregate.

Voice identity and disclosure rules vary by jurisdiction and use case, so the product needs a policy matrix — when the agent must announce it is AI, when calls are recorded, how consent is captured — implemented as configuration rather than hard-coded scripts. Test disclosure comprehension with real callers, because a legally sufficient announcement delivered at machine speed in the first two seconds may satisfy counsel while leaving callers genuinely deceived. Trust metrics should include whether callers felt misled, asked in post-call surveys by slice.

### Sources

- Whisper speech recognition paper: https://arxiv.org/abs/2212.04356
- OpenAI speech-to-text guide: https://platform.openai.com/docs/guides/speech-to-text

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

voice = latency + trust + resolution, in that order

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Primary: resolution rate without human, CSAT, cost per resolved call; guardrails: complaint rate, repeat-call rate within 7 days. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to voice = latency + trust + resolution, in that order; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Latency budget: response gap users tolerate (~<800ms feels natural); barge-in, interruption handling, accent/language coverage slices. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Handoff: warm transfer with transcript+summary, never make user repeat; handoff rate by intent is a quality signal, not failure. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove voice = latency + trust + resolution, in that order, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Voice agent product metrics”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is voice = latency + trust + resolution, in that order. I would start by primary: resolution rate without human, CSAT, cost per resolved call; guardrails: complaint rate, repeat-call rate within 7 days. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

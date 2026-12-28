---
title: Contact-centre voice agent deployment
group: Forward Deployed PM
order: 90
---
# Contact-centre voice agent deployment

> Category: Voice / deployment · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Deploy a voice agent for a 500-seat contact centre. Adoption by agents and customers, quality bar, handoff.

## Solution

### Points

- Start agent-assist (live transcription, suggested answers) to build trust and data; then autonomous for narrow intents.
- Quality: call QA sampling, latency, accent/language slices, disclosure, warm handoff with context.
- Agent change plan: role evolution to complex cases, incentives not tied to competing with the bot.
- Metrics: containment with CSAT held, repeat calls, agent attrition/satisfaction as guardrail.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is agents must trust it before customers hear it.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
500-seat contact centre
        |
        v
Phase 1: agent-assist (live transcription, suggested answers)
         builds trust + training data
        |
        v
Phase 2: autonomous voice agent, narrow intents only
        |
        v
Quality: call QA sampling | latency | accent/language slices
         disclosure to caller | warm handoff with context
        |
        v
Agents move to complex cases; incentives not vs the bot
Metrics: containment with CSAT held, repeat calls, attrition
```

## Deep dive — derivations, edge cases and decision rules

**Voice is a latency and trust budget before it is a language problem.** A caller experiences one number: the pause after they stop speaking. That pause decomposes as $T = T_{\mathrm{endpoint}} + T_{\mathrm{ASR}} + T_{\mathrm{LLM}} + T_{\mathrm{TTS}} + T_{\mathrm{network}}$, and each term has a tail, so design to the 95th percentile rather than the mean. Endpointing is the subtle term: cut too early and you interrupt slow speakers, older callers, and anyone thinking aloud; wait too long and the agent feels deaf, so callers repeat themselves and barge-in rates climb. Containment economics need the same care. Define cost per genuinely resolved contact as

$$C_{\mathrm{resolved}} = \frac{C_{\mathrm{bot}} + h\,C_{\mathrm{handoff}} + r\,C_{\mathrm{repeat}}}{q}$$

where $h$ is handoff probability, $r$ the probability of a repeat contact within seven days, and $q$ the probability the original need was actually met. A bot can raise nominal containment while worsening $C_{\mathrm{resolved}}$ if it traps callers, produces confident wrong answers, or hands off without context so the human restarts the call. Agent-assist first is therefore not timidity; it generates labelled transcripts, exposes accent and code-switching slices, and lets agents veto suggestions, which measures where autonomy is safe intent by intent.

**Hypothetical sensitivity (invented numbers).** Imagine 180,000 calls a month, average handle time 6.4 minutes, and loaded agent cost ₹7 per minute, so a fully handled call costs ₹44.80 in agent time. The voice agent costs ₹18 per contained call, saving ₹26.80 each, while platform, telephony integration, QA, and tuning cost ₹11.50 lakh monthly. Break-even containment is $1{,}150{,}000 / (180{,}000 \times 26.80) \approx 23.8\%$ of all calls. At 32% containment the programme clears its fixed costs, but if 12% of contained callers ring back within a week and each repeat costs the full ₹44.80, effective saving per contained call falls by ₹5.38 to ₹21.42 and break-even containment rises to about 29.8%. The sensitivity to repeats, not headline containment, is the number to defend in the room.

**Probes interviewers add.** *Word-error rate is fine overall but poor for one regional accent — ship?* No: slice QA by accent, language, age proxy where lawful, and noise condition, and keep those slices on agent-assist until parity is demonstrated. *Callers do not realise it is AI?* Disclose at the start, in plain language, and remember outbound artificial-voice calls can trigger consent rules that inbound service calls do not. *Agents sabotage suggestions because containment threatens their jobs?* Change the incentive: measure agents on complex-case resolution and QA, publish the role-evolution plan, and involve agent champions in intent selection. *A caller in distress or mentioning self-harm reaches the bot?* Immediate warm transfer with context, no containment credit, and a scripted holding response while the human joins.

**Decision rules.** If p95 response latency exceeds 1.2 seconds on production telephony, then keep the intent in agent-assist regardless of offline accuracy. If seven-day repeat rate for bot-contained calls is more than 3 percentage points above the human baseline, then remove that intent from autonomy and diagnose before re-launching. If CSAT for any language slice drops more than 4 points against its own baseline over two weeks, then freeze expansion into that slice. If handoff summaries are missing account context in more than 2% of sampled transfers, then treat containment gains as invalid until the integration is fixed.

Staffing arithmetic should be shown, not assumed: containment does not delete work uniformly, it deletes easy calls and leaves a harder residual queue, so average handle time for human agents will rise even as total minutes fall. Forecast rosters on residual case-mix, protect agent breaks during the transition, and report handle time separately for bot-escalated and direct human calls or the workforce plan will quietly break.

### Sources
- [FCC, Unlawful Communications — AI-generated voices under the TCPA](https://www.fcc.gov/enforcement/bureau-priorities/unlawful-communications)
- [EUR-Lex, Rules for trustworthy artificial intelligence in the EU](http://eur-lex.europa.eu/legal-content/EN/TXT/?uri=legissum:4762484)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

agents must trust it before customers hear it

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Agent change plan: role evolution to complex cases, incentives not tied to competing with the bot. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around agents must trust it before customers hear it: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Start agent-assist (live transcription, suggested answers) to build trust and data; then autonomous for narrow intents. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to agents must trust it before customers hear it; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Quality: call QA sampling, latency, accent/language slices, disclosure, warm handoff with context. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove agents must trust it before customers hear it and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Contact-centre voice agent deployment”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is agents must trust it before customers hear it. I would start by start agent-assist (live transcription, suggested answers) to build trust and data; then autonomous for narrow intents. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

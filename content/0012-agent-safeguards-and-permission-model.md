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

## Deep dive — derivations, edge cases and decision rules

Permission design for agents is risk budgeting over actions, not a settings page. Each action class has a probability of agent error $p_e$, a blast radius $B$ (money moved, people contacted, irreversibility), and a detection lag. Expected harm per action is roughly $p_e \times B$, but the tail matters more than the mean: a rare ₹2 lakh erroneous payment or a message sent to the wrong executive dominates a thousand harmless calendar holds. So classify by reversibility times blast radius, and let autonomy be earned per class as measured error rates fall:

$$
\text{Auto-approve only if } \hat p_e^{\text{upper}} \times B < H_{\text{budget}}
\ \text{and action is reversible or capped}
$$

using an upper confidence bound on $p_e$, not the point estimate, because early samples are small. Scoped grants implement the cap: this merchant, up to ₹X, this week, these tools, expiring by default. Least privilege is enforced at the tool layer — the agent literally cannot call a beneficiary-change tool in a booking task — rather than by asking the model nicely in a prompt, because prompt injection turns polite instructions into suggestions.

Approval UX is itself a failure mode. If users approve 40 actions daily, they rubber-stamp, and the human-in-the-loop becomes liability theatre. So approvals must be rare, consequential and legible: a preview showing recipient, amount, what changes and what cannot be undone, with anomalies highlighted (“new payee”, “3x usual amount”). Measure approval latency and override rate; approvals granted in under two seconds at scale are evidence the control has stopped functioning. Audit logs, one-tap undo where possible, revocation and a kill switch complete the loop, and near-misses are reviewed like incidents because they estimate $p_e$ before harm does.

**Hypothetical sensitivity example.** Hypothetically, an agent makes 20,000 travel bookings monthly. Auto-search and hold errors cost ₹0 (reversible). Payment errors occur at $p_e=0.4\%$ with average loss ₹7,500 if uncaught: expected monthly loss $=20{,}000\times0.004\times7{,}500=₹6{,}00{,}000$. Requiring confirmation above ₹5,000 catches, say, 92% of erroneous payments while adding approval to 35% of bookings — 7,000 approvals, too many, fatigue follows. Better: confirm only on anomaly signals (new merchant, price jump, traveller mismatch) covering 6% of bookings but 85% of errors: residual expected loss $=₹6{,}00{,}000\times0.15=₹90{,}000$, with 1,200 meaningful approvals. Break-even: if each approval costs the user 40 seconds valued at ₹300/hour, 1,200 approvals cost about ₹4,000 in time to save ₹5.1 lakh — obviously worth it; 7,000 approvals cost ₹23,300 in time and, worse, train rubber-stamping that lowers catch rate. Sensitivity: halving $p_e$ through better evals halves residual loss, which is how autonomy expands — evidence first, then fewer confirmations.

Probes: “A prompt injection in an email tells the agent to forward documents.” Tool scoping, data/instruction separation, and confirmation for external sends containing attachments are the defence; the model must treat email content as data. “User grants ‘always allow’.” Cap even standing grants by amount, counterparty and expiry, with periodic re-confirmation. “Agent booked the wrong date but within policy.” Recovery is product: undo windows, free-change detection, proactive apology and credit, logged as a near-miss against that action class. “Enterprise admin wants control.” Policy is set at org, team and user layers, with the strictest winning and every override attributable.

Decision rules: if an action is irreversible and $B$ exceeds the user's cap, then step-up confirmation is mandatory regardless of past success. If approval rate exceeds roughly 20% of actions or median approval time collapses, then redesign triggers — the control is failing. If measured $\hat p_e^{\text{upper}}$ for a class rises above its budget, then autonomy for that class is revoked until evals clear again. If a tool is not needed for the task, then it is not in the agent's scope, full stop.

### Sources

- OWASP Top 10 for LLM Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- Model Context Protocol: https://modelcontextprotocol.io/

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

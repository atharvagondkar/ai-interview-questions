---
title: Anthropomorphising AI
group: AI Product Manager
order: 21
---
# Anthropomorphising AI

> Category: Trust / ethics · Difficulty: hard · Company: Anthropic · Status: single report · Sourcename: Screna — Anthropic interview reports (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Users treat your assistant as a friend/confidant. Is that good product? Design your stance on anthropomorphism.

## Solution

### Points

- Distinguish functional warmth (helpful tone) from claims of feelings/consciousness — never deceive about being AI.
- Dependency risks: vulnerable users, minors, grief/romance use; design friction, reality reminders, crisis resources where appropriate.
- Metrics: watch for dependency signals (session length spikes, distress language) as guardrails, not engagement wins.
- Policy stance you can defend publicly; test with red-team scenarios and vulnerable-user research, not just average users.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Anthropomorphising AI”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — warmth without deception or dependency — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
User treats assistant as friend / confidant
        |
        v
[Functional warmth: helpful tone]
        |   never claims feelings / consciousness
        v
Dependency signals? distress, session spikes, minors,
grief/romance use
   | no                    | yes
   v                       v
Normal help          Friction + reality reminder
                     + crisis resources where apt
Guardrail metric, not an engagement win
```

## Deep dive — derivations, edge cases and decision rules

Anthropomorphism is not one dial but at least three separable design choices: linguistic warmth, claimed inner states, and relationship framing over time. Warmth — remembering preferences, using a natural tone, acknowledging frustration — improves task completion and accessibility. Claiming feelings, consciousness or personal attachment is deception about what the system is. Relationship framing, such as streaks that punish absence, jealousy scripts or "I missed you" nudges, manufactures dependency even if every individual sentence is technically hedged. A defensible stance permits the first, forbids the second, and treats the third as a guardrail metric problem, because harm accumulates through session patterns rather than single outputs. That distinction lets you defend publicly why the assistant can sound kind without pretending to be a friend.

Dependency risk can be modelled as a hazard that grows with vulnerable-state exposure and substitution for human contact:

$$R = \sum_{u} E_u \times V_u \times S_u$$

where $E_u$ is emotionally intimate engagement for user segment $u$, $V_u$ is vulnerability (minors, grief, loneliness, crisis language) and $S_u$ is substitution, meaning the assistant displacing rather than bridging to human support. Engagement dashboards optimise $E$ while ignoring $V$ and $S$, which is why long sessions from distressed users must appear on the safety dashboard as a warning, not in the growth review as a win. Design levers reduce different terms: reality reminders and identity clarity reduce mistaken belief, friction and session nudges reduce $E$ in risky contexts, and warm referrals to people and crisis resources reduce $S$.

Hypothetical sensitivity example: imagine $1{,}000{,}000$ monthly users, of whom $2\%$ show recurring distress-and-attachment signals, averaging $40$ intimate sessions monthly versus $8$ for others. That segment contributes $20{,}000 \times 40 = 800{,}000$ sessions, while the remaining $980{,}000 \times 8 = 7{,}840{,}000$; so $2\%$ of users generate about $9.3\%$ of sessions and a far larger share of risk. If a design change lifts overall retention $1\%$ but raises distressed-segment session frequency $15\%$, the extra $120{,}000$ high-risk sessions must be weighed against retention, not hidden inside it. Break-even framing: if policy tolerates at most a $5\%$ rise in high-risk sessions for any engagement feature, this change fails regardless of revenue. Sensitivity: better detection that halves false positives in the distress classifier makes the guardrail cheaper to enforce, so classifier quality is a product investment, not only a safety cost.

Edge cases interviewers probe: a grieving user who finds comfort and asks the assistant to role-play a deceased spouse; refuse impersonation while offering supportive, clearly-AI conversation and human resources. A minor seeking romance requires hard boundaries and age-appropriate redirection, never negotiated warmth. A lonely adult with no crisis signals deserves respect for autonomy, so friction should be proportionate rather than pathologising ordinary companionship. Cultural variation in expressing emotion means red-team scenarios must cover more than one communication style before thresholds are set.

Decision rules: if the model would claim feelings or consciousness, then block and rewrite; if distress plus attachment signals cross threshold, then introduce reality reminders, reduce relationship framing and surface human support; if an engagement experiment worsens dependency guardrails, then it does not ship even when retention rises. If users systematically believe the assistant is human in comprehension testing, then identity disclosure is failing and must be redesigned, not merely enlarged in fine print.

Measurement should include comprehension, not only behaviour: periodically ask sampled users, in-product or in research, whether they believe the assistant has feelings, remembers them like a person, or would miss them, and track mistaken-belief rates by design variant. A persona change that lifts satisfaction while doubling mistaken belief is not a warmth improvement; it is deception creep. Pair that with qualitative research among bereaved, lonely and younger users, whose interpretations of the same copy differ sharply from the median adult user your dashboard represents.

### Sources

- Anthropic research on Claude's character: https://www.anthropic.com/research/claude-character
- FTC guidance on AI claims: https://www.ftc.gov/business-guidance/blog/2023/03/keep-your-ai-claims-check

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

warmth without deception or dependency

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Dependency risks: vulnerable users, minors, grief/romance use; design friction, reality reminders, crisis resources where appropriate. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Metrics: watch for dependency signals (session length spikes, distress language) as guardrails, not engagement wins. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around warmth without deception or dependency: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Distinguish functional warmth (helpful tone) from claims of feelings/consciousness — never deceive about being AI. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove warmth without deception or dependency, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Anthropomorphising AI”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is warmth without deception or dependency. I would start by distinguish functional warmth (helpful tone) from claims of feelings/consciousness — never deceive about being AI. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

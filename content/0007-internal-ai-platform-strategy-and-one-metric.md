---
title: Internal AI platform: strategy and one metric
group: AI Product Manager
order: 7
---
# Internal AI platform: strategy and one metric

> Category: Platform / metrics · Difficulty: hard · Company: Not named in source (Exponent bank via Garage Labs) · Status: multi-source reported · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You own an internal AI platform other teams build agents on. What is your strategy, and if you could own only one metric, what would it be?

## Solution

### Points

- One metric candidates: weekly active agents in production serving real users, or successful task completions by platform-built agents — pick outcome, not registrations/API calls.
- Strategy: paved roads (identity, tools/MCP registry, evals, observability, guardrails) so teams ship safely without rebuilding; opinionated defaults, escape hatches.
- Adoption: lighthouse teams, migration help, office hours; measure time-to-first-production-agent as the leading indicator.
- Governance: permission model, cost attribution per team, model routing; platform team judged on builders' outcomes, not platform features shipped.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Internal AI platform: strategy and one metric”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — platform value = other teams' shipped outcomes — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Builder teams
     |
     v
[Paved road: identity | tools/MCP registry | evals]
[             observability | guardrails          ]
     |
     v
[Agents in production serving real users]
     |
     v
Metric: successful task completions
Leading: time-to-first-production-agent
Governance: permissions, cost attribution, model routing
```

## Deep dive — derivations, edge cases and decision rules

An internal AI platform is a tax-or-multiplier question. Every team can already call a model API; the platform earns its existence only if the paved road — identity, tool registry, evals, observability, guardrails, cost attribution — gets a safe agent into production faster than the do-it-yourself path, without quietly lowering the safety bar. The one metric should therefore count outcomes on the paved road, for example weekly successful task completions by platform-built agents serving real users, with success defined per use case and audited. Decompose it so gaming is visible:

$$
M = A_{\text{prod}} \times T_{\text{per agent}} \times s
$$

where $A_{\text{prod}}$ is agents with real traffic, $T$ tasks per agent, and $s$ the verified success rate. Registrations inflate $A$ without traffic; raw API calls inflate $T$ without success; self-reported success inflates $s$. Reporting the three factors beside $M$ makes each gaming strategy legible. Time-to-first-production-agent is the leading indicator, $M$ is the outcome, and policy-violation rate plus cost per successful task are guardrails that can veto a good-looking $M$.

Strategy follows from where teams actually stall. Most do not stall on prompt cleverness; they stall on tool permissions, data access approvals, eval design, and “who is paged when the agent emails a customer wrongly?” So the platform's roadmap is a sequence of unblockings: scoped tool credentials, a registry with owners and risk tiers, eval templates per domain, trace replay, and a launch review that is fast for read-only agents and rigorous for money-moving ones. Opinionated defaults with escape hatches: a team may bring its own model or framework, but it may not bring its own unaudited permission model.

**Hypothetical sensitivity example.** Hypothetically, 60 teams attempt agents in a quarter. Without the platform, 18 reach production, each completing 800 tasks weekly at $s=0.82$: $M=18\times800\times0.82=11{,}808$ successful tasks weekly. With paved roads, 34 reach production, tasks average 650 (smaller teams now included), $s=0.86$: $M=34\times650\times0.86\approx19{,}006$, up 61%. If platform overhead instead slows teams so only 22 launch and $s$ is unchanged, $M=22\times800\times0.82=14{,}432$ — still up, but the platform team should ask why launch conversion, not quality, is limiting. Break-even: at 650 tasks and $s=0.86$, the platform needs more than $11{,}808/(650\times0.86)\approx21.1$, i.e. 22 production agents, to beat the DIY baseline. Sensitivity: a 5-point success-rate gain on 34 agents is worth about $34\times650\times0.05=1{,}105$ weekly successes, comparable to adding two whole agents — evals and guardrails are growth levers, not compliance drag.

Probes: “A flagship team refuses the platform.” Treat it as data: interview for the missing capability, offer migration help, and let them run if they meet the same audit/permission bar; mandating adoption before value is proven creates shadow agents. “Finance wants cost per team.” Attribute inference, tool and human-review cost per successful task, and show teams their own bill before finance does. “A platform agent causes an incident.” Blast radius is bounded by scoped grants and kill switches; the post-mortem must distinguish platform defect from team misuse, or trust collapses for both. “Why not just buy a vendor?” Buy commodity layers, build the permission/eval/audit layer that encodes your company's risk — that is the part no vendor can know.

Decision rules: if time-to-first-production does not fall quarter over quarter, then the platform is a tax and its roadmap must be re-cut around the top stall. If $M$ grows while $s$ or policy-violation guardrails degrade, then freeze new high-risk launches until quality recovers. If a capability is used by fewer than three teams after two quarters, then deprecate it into an escape hatch. If a team needs an exception to permission scoping, then it needs a named risk owner and an expiry date, not a permanent waiver.

### Sources

- Model Context Protocol, open tool/context standard: https://modelcontextprotocol.io/
- Backstage, internal developer platform: https://backstage.io/

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

platform value = other teams' shipped outcomes

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Strategy: paved roads (identity, tools/MCP registry, evals, observability, guardrails) so teams ship safely without rebuilding; opinionated defaults, escape hatches. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Adoption: lighthouse teams, migration help, office hours; measure time-to-first-production-agent as the leading indicator. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around platform value = other teams' shipped outcomes: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: One metric candidates: weekly active agents in production serving real users, or successful task completions by platform-built agents — pick outcome, not registrations/API calls. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove platform value = other teams' shipped outcomes, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Internal AI platform: strategy and one metric”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is platform value = other teams' shipped outcomes. I would start by one metric candidates: weekly active agents in production serving real users, or successful task completions by platform-built agents — pick outcome, not registrations/API calls. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

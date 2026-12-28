---
title: Change management and champions
group: Forward Deployed PM
order: 81
---
# Change management and champions

> Category: Adoption / change · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Operators resist the new AI workflow ('it'll replace us / it's extra work'). Design the change plan.

## Solution

### Points

- Recruit respected operators as champions early; co-design workflow, credit them publicly.
- Remove work, don't add: AI step replaces a hated step; if it adds clicks, redesign before training.
- Training in workflow (short, role-specific, on real cases), office hours, feedback loop with visible fixes.
- Manager alignment: goals/incentives updated so using the tool is rewarded, not extra.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is adoption is a people system.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Operator resistance: 'replaces us / extra work'
                        |
                        v
Recruit respected operators as champions; co-design
                        |
                        v
AI step replaces a hated step (adds clicks? redesign first)
                        |
                        v
Role-specific training on real cases + office hours
                        |
                        v
Feedback loop with visible fixes shipped
                        |
                        v
Manager goals/incentives reward using the tool
```

## Deep dive — derivations, edge cases and decision rules

Adoption is multiplicative, not additive. An operator uses the workflow only if they know it exists, believe it helps rather than threatens them, can operate it under time pressure, and are not punished by their manager's targets for doing so. Model weekly active use for a team as $A = N \times a \times d \times k \times r$, where $N$ is eligible operators and $a,d,k,r$ are the fractions clearing awareness, desire, knowledge/ability, and reinforcement. The derivation matters because the smallest factor caps everything: raising training quality $k$ from $0.80$ to $0.95$ gains little if desire $d=0.35$ because operators expect headcount cuts. Champions act mainly on $d$ and $r$: a respected peer demonstrating a hated step disappearing is evidence no vendor slide provides, and public credit makes helping others status-positive rather than extra unpaid work. Measure each factor separately — attendance for $a$, pulse survey and opt-in rate for $d$, task completion without help for $k$, and repeat use in week four for $r$ — otherwise a flat usage curve tells you nothing about which lever to pull.

$$A = N \cdot a \cdot d \cdot k \cdot r, \qquad \frac{\partial A}{\partial d} = \frac{A}{d}$$

The elasticity form says a proportional improvement in the weakest factor yields the same proportional gain in adoption, so diagnose the minimum before funding more of what is already strong.

**Hypothetical sensitivity (invented numbers, distinct from the example above).** Suppose $N=240$ claims handlers, with $a=0.90$, $d=0.45$, $k=0.80$, $r=0.70$, giving $A=240 \times 0.90 \times 0.45 \times 0.80 \times 0.70 \approx 54$ weekly users. A champion programme costing ₹3,00,000 per quarter lifts $d$ to $0.65$ and $r$ to $0.80$, so $A \approx 90$, or 36 extra users. If each active user saves 3.5 hours weekly at a loaded ₹650/hour, incremental value is $36 \times 3.5 \times 650 \times 13 \approx$ ₹10.6 lakh per quarter. Break-even needs only $300{,}000/(3.5 \times 650 \times 13) \approx 10.2$, i.e. 11 extra sustained users; equivalently $d$ must rise from $0.45$ to about $0.54$ holding the rest fixed. If desire stays below that, spend on job-security messaging and workflow redesign, not more training seats.

Edge cases interviewers probe: champions chosen by management rather than peers become seen as informers, so let teams nominate and rotate the role; a unionised or works-council site needs formal consultation before telemetry on individuals, so report team-level usage only; night shifts miss office hours, so record role-specific walkthroughs and staff one champion per shift; if the tool genuinely removes tasks, say which roles change and fund reskilling rather than promising nobody is affected; super-users can hoard complex cases and distort metrics, so track case mix, not just volume.

Sequence the first six weeks explicitly: week one, shadow operators and map which hated step disappears; week two, champions co-design prompts and escalation paths on their own hardest cases; weeks three and four, one team pilots while a matched team waits, giving a credible comparison; week five, champions — not vendors — demo results to neighbouring teams; week six, managers publish updated targets reflecting assisted handling times. If the pilot team shows no time saving by week four, stop evangelising and return to workflow design, because enthusiasm cannot compensate for a tool that adds work.

Decision rules: if $d<0.50$ in the pulse survey, then pause rollout expansion and fix incentives and job-impact messaging first; if task completion without help is below $75\%$ after two sessions, then simplify the workflow instead of adding training; if week-four repeat use falls below $60\%$ of week-one users, then inspect manager targets and remove any metric that penalises AI-assisted handling time; if a champion's team lags the site median by over 15 points, then replace or support that champion rather than blaming operators; if added clicks exceed removed clicks in time-and-motion sampling, then do not launch until parity is reached.

### Sources

- [Prosci ADKAR Model](https://www.prosci.com/methodology/adkar)
- [Microsoft Learn: Drive Microsoft 365 Copilot adoption](https://learn.microsoft.com/en-us/training/modules/implement-microsoft-365-copilot/8-drive-microsoft-365-copilot-adoption)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

adoption is a people system

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Remove work, don't add: AI step replaces a hated step; if it adds clicks, redesign before training. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Training in workflow (short, role-specific, on real cases), office hours, feedback loop with visible fixes. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around adoption is a people system: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Recruit respected operators as champions early; co-design workflow, credit them publicly. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove adoption is a people system and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Change management and champions”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is adoption is a people system. I would start by recruit respected operators as champions early; co-design workflow, credit them publicly. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

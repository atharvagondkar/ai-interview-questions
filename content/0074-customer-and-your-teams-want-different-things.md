---
title: Customer and your teams want different things
group: Forward Deployed PM
order: 74
---
# Customer and your teams want different things

> Category: Behavioural / alignment · Difficulty: medium · Company: — · Status: interviewer-published · Sourcename: FirstWho — Forward Deployed PM interview kit

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Walk through a time the customer and your own teams wanted different things and you had to sort it out.

## Solution

### Points

- Map interests behind positions: customer outcome, sales quota, eng maintainability, support load.
- Create options with trade-offs quantified; decide with a principle (customer outcome + generalisability) stated upfront.
- Communicate decision and dissent handling; document so it doesn't reopen weekly.
- Result + what process changed so the conflict surfaces earlier next time.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is translator and arbiter, not messenger.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Deep dive — derivations, edge cases and decision rules

The mechanism underneath most customer-versus-internal conflicts is that each party is optimising a different objective over a different horizon, and the forward-deployed PM is the only person who sees all the objective functions. Write the choice as maximising a weighted sum $U = w_c V_c + w_g V_g - w_m M$, where $V_c$ is this customer's outcome value, $V_g$ is generalisable value across future accounts, and $M$ is maintenance burden; sales implicitly sets $w_g\approx 0$, platform engineering sets $w_c$ low, and support prices $M$ highest because they inherit the pager. Naming the weights in the room converts a positional fight ("just build the integration") into a parameter disagreement that can actually be settled, because people rarely dispute each other's arithmetic once the trade-off is explicit. The second mechanism is option value: a configurable primitive that satisfies 80% of the request preserves the option to serve the next five accounts, whereas a hard-coded branch destroys it, so the correct comparison is not build cost today but build cost plus the discounted cost of every future divergence the branch forces.

$$U(\text{option}) = w_c V_c + w_g \sum_{j=1}^{N}\frac{V_j}{(1+r)^{t_j}} - w_m \sum_{t=1}^{T}\frac{M_t}{(1+r)^t}$$

Interests behind positions also have a time structure: the customer's deadline is usually a real external event (audit, renewal, board meeting), while internal resistance is often about an unpriced externality. Asking "what breaks, for whom, on what date, if we do the other thing?" separates hard constraints from preferences, and preferences can be traded — for example shipping the customer-specific report now in exchange for the customer funding the general connector next quarter.

**Hypothetical worked example (illustrative only).** A customer demands a bespoke approval workflow; sales wants it to close a hypothetical ₹80 lakh deal, engineering estimates 6 engineer-weeks to build and 0.5 engineer-weeks per quarter to maintain, while a configurable rules engine takes 10 weeks but serves an expected 7 similar accounts. At a loaded ₹2.5 lakh per engineer-week, bespoke costs ₹15 lakh build plus ₹5 lakh a year maintenance; over three years that is ₹30 lakh for one account. The rules engine costs ₹25 lakh build plus ₹2.5 lakh a year, totalling ₹32.5 lakh, but spread over 8 accounts it is about ₹4 lakh per account. Break-even account count $N^*$ solves $25 + 7.5 = N^* \times$ per-account bespoke-equivalent value; if each additional account avoids even ₹6 lakh of bespoke work, $N^* \approx 5.4$, so the platform bet wins if you credibly expect six or more similar customers within the maintenance horizon, and loses if this customer is genuinely unique. Sensitivity: if maintenance of the bespoke branch is really 1.5 weeks a quarter, its three-year cost jumps to ₹60 lakh and the platform wins at just three accounts.

Edge cases: the customer request is actually a regulatory requirement in disguise — then $w_c$ is effectively infinite and you build it, but generalise the compliance primitive. Your own sales team promised it before consulting anyone — separate the commitment problem from the product problem, honour or renegotiate the promise explicitly, and fix the pre-sale review gate so it cannot recur. Engineering's objection is aesthetic rather than economic — demand the maintenance estimate in weeks; unquantified objections get discounted. The customer is your largest account and the "generalisable" roadmap is speculative — weight realised revenue above hypothetical pipeline and say so plainly.

Decision rules: if three or more named accounts share the underlying need, then build the configurable version even if it slips this deal by two weeks. If the bespoke path creates a fork that blocks security patches, then refuse it regardless of deal size. If disagreement persists after one quantified options memo, then escalate to a single named approver with a decision date, rather than relitigating in weekly meetings. If you lose the argument, then document the dissent, the expected cost, and the revisit trigger, and commit fully in front of the customer.

### Sources
- [Amazon — Leadership Principles](https://www.aboutamazon.com/about-us/leadership-principles)
- [Atlassian Team Playbook — DACI decision framework](https://www.atlassian.com/team-playbook/plays/daci)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

translator and arbiter, not messenger

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Create options with trade-offs quantified; decide with a principle (customer outcome + generalisability) stated upfront. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Communicate decision and dissent handling; document so it doesn't reopen weekly. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around translator and arbiter, not messenger: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Map interests behind positions: customer outcome, sales quota, eng maintainability, support load. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove translator and arbiter, not messenger and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Customer and your teams want different things”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is translator and arbiter, not messenger. I would start by map interests behind positions: customer outcome, sales quota, eng maintainability, support load. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

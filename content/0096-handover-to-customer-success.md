---
title: Handover to customer success
group: Forward Deployed PM
order: 96
---
# Handover to customer success

> Category: Handover · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Deployment is stable. Design handover to CS/support and your exit criteria as FDPM.

## Solution

### Points

- Criteria: adoption + quality stable 4+ weeks, runbooks, eval gates automated, support trained, sponsor agrees.
- Handover artefacts: architecture, decisions log, eval reports, open risks, expansion map.
- Hypercare taper: office hours → async → QBR cadence; named escalation path remains.
- Success = account renews/expands without you in the room.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is exit when the system runs without heroics.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Exit criteria met?
adoption + quality stable 4+ weeks | runbooks ready
eval gates automated | support trained | sponsor agrees
                        |
                        v
Handover pack: architecture, decisions log, eval reports
open risks, expansion map
                        |
                        v
Hypercare taper: office hours --> async --> QBR cadence
                        |
                        v
Named escalation path remains after FDPM exits
Success: account renews/expands without you in the room
```

## Deep dive — derivations, edge cases and decision rules

**Exit criteria should prove the system runs without heroics, statistically.** Four calm weeks can be luck. The FDPM's tacit knowledge — which alert matters, which customer stakeholder to call, which eval slice lies — must be converted into artefacts and drills before exit: runbooks that a named support engineer has actually executed in a game day, eval gates that block a bad release without a human remembering to check, and an escalation path tested end-to-end. Frame hypercare as insurance with a price. Keeping extra coverage costs $C_h$ per month and reduces the probability of a major incident or failed renewal event from $p_0$ to $p_1$, with loss $L$ if it occurs. Continued hypercare is justified only while

$$C_h < (p_0 - p_1)\,L$$

and the taper decision is simply re-evaluating that inequality as $p_0 - p_1$ shrinks with stability. Availability arithmetic supports the same point: an error budget that is barely consumed over a rolling quarter, with burn rate near zero, is evidence; a single quiet month after a chaotic launch is an anecdote. Handover quality also shows in queue behaviour — median time to first response, percentage of tickets resolved from runbooks without FDPM involvement, and repeat-incident rate — because those measure whether knowledge transferred, not whether documents were emailed.

**Hypothetical sensitivity (invented numbers).** Suppose keeping the FDPM at 0.6 FTE costs ₹4.80 lakh a month, while the CS-plus-support model costs ₹1.90 lakh, so hypercare premium $C_h$ is ₹2.90 lakh monthly. A major incident or trust-breaking failure costs an estimated ₹18 lakh in credits, remediation, and renewal risk. Break-even requires hypercare to cut monthly major-incident probability by at least $2.90 / 18 \approx 16.1$ percentage points. If observed risk has fallen from 22% to 9% a month as the deployment stabilised, the reduction is 13 points — valuable, but no longer enough to justify 0.6 FTE; tapering to roughly 0.25 FTE of office-hours coverage, at about ₹1.20 lakh premium, restores the inequality with margin. The sensitivity gives the sponsor a respectful, numeric exit conversation instead of an abrupt disappearance or indefinite shadowing.

**Probes interviewers add.** *The sponsor leaves a month after handover?* The handover pack must include the value story, baseline, and stakeholder map so CS can re-onboard a successor without the FDPM returning as archaeologist. *Eval gates are green but customers complain?* The golden set has drifted from production; add complaint-derived cases and re-baseline before exit, or hand over a known-blind instrument. *Support resolves tickets by escalating everything to engineering?* Runbook coverage is fictional; require a drill where support resolves the top five incident types unaided. *Expansion opportunity appears during taper?* Scope it as a new wedge with its own criteria rather than letting it silently extend hypercare forever.

**Decision rules.** If adoption and quality hold within agreed bands for four consecutive weeks and error-budget burn stays below 25% of the monthly budget, then begin the taper. If support resolves fewer than 80% of sampled tickets from runbooks without FDPM help, then delay exit and fix the runbooks or training. If a severity-one incident occurs during taper, then step back one hypercare level and write a blameless postmortem with owned actions before resuming. If no named escalation owner is reachable in a tested drill, then handover is not complete regardless of document quality.

Close with a dated re-entry trigger rather than a vague promise to stay close: for example, the FDPM rejoins for a defined fortnight if quality burn, ticket backlog, or sponsor escalation crosses named thresholds within two quarters. Written triggers protect CS autonomy in normal times while giving the customer confidence that exit is a transfer of ownership, not abandonment.

### Sources
- [Google SRE Book, Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/)
- [NIST SP 800-61 Rev. 3, Incident Response Recommendations and Considerations](https://doi.org/10.6028/NIST.SP.800-61r3)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

exit when the system runs without heroics

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Hypercare taper: office hours → async → QBR cadence; named escalation path remains. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around exit when the system runs without heroics: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Criteria: adoption + quality stable 4+ weeks, runbooks, eval gates automated, support trained, sponsor agrees. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to exit when the system runs without heroics; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove exit when the system runs without heroics and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Handover to customer success”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is exit when the system runs without heroics. I would start by criteria: adoption + quality stable 4+ weeks, runbooks, eval gates automated, support trained, sponsor agrees. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

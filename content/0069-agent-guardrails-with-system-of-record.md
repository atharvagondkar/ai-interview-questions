---
title: Agent guardrails with system of record
group: Forward Deployed PM
order: 69
---
# Agent guardrails with system of record

> Category: Agents / guardrails · Difficulty: very hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Deploy an agent that updates the customer's CRM/ticketing system of record. Design guardrails and accountability.

## Solution

### Points

- Classify writes: additive notes auto; status/owner changes confirm; deletes/merges never autonomous.
- Every write: source evidence attached, actor identity = agent + approver, full audit log, one-click revert.
- Permissions mirror the human user's access — agent never sees or writes beyond the operator's rights.
- Rollout: shadow (propose only) → approve-to-write → auto for proven low-risk classes; error budget per class.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is writes to system of record need approval, audit, undo.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Operator request --> Agent proposes write + source evidence
                              |
                              v
                     Classify the write
        +---------------------+---------------------+
        v                     v                     v
 Additive note          Status/owner change    Delete/merge
 auto-write             human confirms         never autonomous
        +---------------------+---------------------+
                              v
CRM/ticketing system of record (operator's permissions only)
                              |
                              v
Audit log: agent + approver + evidence --> one-click revert
Rollout: shadow --> approve-to-write --> auto low-risk only
```

## Deep dive — derivations, edge cases and decision rules

### Set autonomy by expected loss, not by confidence theatre

For each write class, compare the saving from autonomy against the expected cost of an undetected error. Let $s$ be human review time saved per write, $p_e$ the agent's error probability for that class measured in shadow mode, $L$ the loss when a wrong write lands (rework, customer impact, compliance exposure), and $d$ the probability downstream checks catch it before harm. Autonomous writing is justified only when

$$ s > p_e \cdot L \cdot (1 - d), \qquad\text{equivalently}\qquad p_e < \frac{s}{L(1-d)} $$

This single inequality explains the whole tiering design: additive notes have small $L$ and high $d$ (a human reads them), so they clear the bar at modest accuracy; status or owner changes misroute work, so $L$ grows and confirmation is required; deletes and merges have near-irreversible $L$ and low $d$, so no plausible $p_e$ qualifies them for autonomy. Two mechanisms keep the inequality honest over time. Idempotency keys and compare-and-swap checks on record version prevent a retried or stale-context agent from double-writing or overwriting a human's newer edit — concurrency, not model quality, causes many real corruption incidents. And the audit record must capture the evidence snapshot the agent saw, because "the model decided" is not an accountable actor when a customer disputes a changed record three months later.

### Hypothetical sensitivity: where the approval line sits

Hypothetical example, invented numbers: the agent proposes 9,000 CRM writes per week. Human confirmation takes 90 seconds at a loaded \$40 per hour, so $s = \$1.00$ per write. For status changes, shadow mode measures $p_e = 0.03$, a wrong status costs $L = \$120$ in misrouted follow-up, and downstream detection $d = 0.5$; expected loss per autonomous write is $0.03 \times 120 \times 0.5 = \$1.80$, exceeding the \$1.00 saving, so confirmation stays. Break-even error rate is $1.00/(120 \times 0.5) \approx 1.7\%$: only when measured $p_e$ falls below that, sustained over several thousand shadow proposals, does auto-write pay. Sensitivity: if review is redesigned to a 20-second diff view, $s$ falls to about \$0.22 and break-even tightens to 0.37% — cheaper review paradoxically argues for keeping humans in the loop longer, a point worth making when a customer demands full autonomy to save labour. For additive notes with $L = \$8$ and $d = 0.8$, break-even is $1.00/(8 \times 0.2) = 62\%$, so autonomy there is safe almost immediately.

### Probes interviewers use here

- "The agent was manipulated by text inside a ticket." Treat record content as untrusted input: instructions come only from the operator and system policy, tool calls are allow-listed per write class, and injected instructions in retrieved text must never widen permissions.
- "Approvers rubber-stamp everything." Measure approval latency and overturn rate; if median review is under three seconds, your confirmation tier is fictional — sample audits and rotate approvers, or admit the class is autonomous and price the risk.
- "A wrong write already reached the customer." Rollback must be one click and rehearsed, with a blast-radius query listing every record the agent touched in the window; untested revert paths fail under pressure.
- "Whose permissions does the agent use at 2 a.m.?" If it acts unattended, it needs its own scoped service identity with narrower rights than any human, never a borrowed admin token.

### Decision rules

- If a write is irreversible or merges identities, then it is never autonomous, at any measured accuracy.
- If shadow-mode $p_e$ for a class exceeds its break-even rate $s/[L(1-d)]$, then the class stays in confirm mode and the gap is reported weekly.
- If approver overturn rate falls below 0.5% while review time collapses, then audit the approvers before expanding autonomy.
- If any write lacks attached source evidence and a revert path, then it does not ship, however accurate the demo looked.

### Sources

- [OWASP, Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [OpenAI Agents SDK, Guardrails documentation](https://openai.github.io/openai-agents-python/guardrails/)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

writes to system of record need approval, audit, undo

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Permissions mirror the human user's access — agent never sees or writes beyond the operator's rights. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around writes to system of record need approval, audit, undo: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Classify writes: additive notes auto; status/owner changes confirm; deletes/merges never autonomous. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to writes to system of record need approval, audit, undo; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Every write: source evidence attached, actor identity = agent + approver, full audit log, one-click revert. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove writes to system of record need approval, audit, undo and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Agent guardrails with system of record”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is writes to system of record need approval, audit, undo. I would start by classify writes: additive notes auto; status/owner changes confirm; deletes/merges never autonomous. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

---
title: Setting a hallucination threshold
group: Forward Deployed PM
order: 70
---
# Setting a hallucination threshold

> Category: Trust / evals · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Customer demands 'zero hallucinations' before rollout. How do you set a threshold and contract around it?

## Solution

### Points

- Reframe: define hallucination classes (unsupported claim, wrong citation, stale fact) with severity; measure each on their golden set.
- Thresholds per use case: internal draft tolerates more than customer-facing or regulated output; abstention/'I don't know' counts as success.
- Containment: citations required, confidence-based routing to human, sampling QA in production with agreed error budget.
- Contract: SLA on measured rate + remediation process, not absolute zero — explain why zero promises are a red flag.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is zero is not achievable; bounded, measured, contained is.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
'Zero hallucinations' demand
            |
            v
Define classes: unsupported claim | wrong citation | stale fact
            |
            v
Measure each class + severity on customer golden set
            |
            v
Threshold by use case: internal draft < customer-facing
                       < regulated output
            |
            v
Containment: citations required + confidence routing
             abstention counts as success + sampled QA
            |
            v
Contract: SLA on measured rate + remediation, not zero
```

## Deep dive — derivations, edge cases and decision rules

### Zero is a claim about sample size, not about the model

Suppose the customer demands proof of zero hallucinations. If you grade $n$ representative answers and observe no failures, the 95% upper confidence bound on the true failure rate is approximately the rule of three,

$$ p_{\text{upper}} \approx \frac{3}{n} $$

so a clean run of 300 answers only bounds the rate below about 1%, and bounding it below 0.1% needs roughly 3,000 consecutive clean, representative, independently graded answers — per use-case slice, not in aggregate. That arithmetic reframes the negotiation: the question becomes which bounded rate, for which severity class, verified on how much evidence, with what containment when (not if) an error escapes. Severity weighting is essential, because a wrong internal draft suggestion and a fabricated regulatory citation are both "hallucinations" but differ by orders of magnitude in loss. Define a severity-weighted rate $R = \sum_c w_c p_c$ over classes $c$ — unsupported claim, wrong citation, stale fact, invented entity — with weights agreed with the customer, and set thresholds on $R$ plus a hard cap on the highest-severity class alone. Abstention then becomes a control knob: the system should answer only when its estimated probability of being wrong sits below a cost-derived cutoff, trading coverage for safety explicitly.

### Hypothetical sensitivity: pricing abstention and review

Hypothetical example, invented numbers: on a 600-answer golden set for customer-facing replies, you observe 9 unsupported claims (1.5%) and 1 fabricated citation (0.17%). The fabricated-citation rate's 95% upper bound is roughly 0.8%, so promising "under 0.1%" on this evidence would be dishonest; you would need about 3,000 clean answers to claim that bound. Now price containment: routing the lowest-confidence 12% of 5,000 weekly answers to human review at \$2.40 per review costs $600 \times \$2.40 = \$1{,}440$ per week. If review catches 85% of errors that would otherwise cost \$60 each in rework and goodwill, and the routed slice contains 4% errors, avoided loss is $600 \times 0.04 \times 0.85 \times \$60 \approx \$1{,}224$ — slightly below review cost, so break-even error concentration in the routed slice is about 4.7%. Sensitivity: if a single escaped fabricated citation triggers a compliance incident costed at \$5,000 rather than \$60, the same review pays for itself many times over, which is why thresholds must be set per severity class with the customer's risk owner, not averaged into one rate.

### Probes interviewers use here

- "A competitor promised zero." Ask what sample size and severity definition backs their promise; offer your measured bound and containment instead of matching an unverifiable claim.
- "Legal wants the threshold in the contract." Contract on the measurement process — golden-set composition, grading rubric, sampling rate, remediation timelines — plus a rate bound, because a bare number without a measurement protocol is unenforceable for both sides.
- "Users complain the system says 'I don't know' too often." That is the coverage side of the trade; report answered-rate alongside error rate so the customer chooses the operating point knowingly.
- "Hallucinations spiked after a document update." Stale or contradictory sources manufacture unsupported claims; version-pin sources, expire superseded documents, and re-run the golden set on every corpus change.

### Decision rules

- If the highest-severity class has any observed failures in grading, then customer-facing rollout waits until containment (citation verification or human routing) is live, whatever the aggregate rate says.
- If the golden set for a slice is under 300 answers, then quote only the rule-of-three bound for that slice, never a point estimate of zero.
- If abstention exceeds the agreed coverage floor (say answers below 80% of in-scope questions), then revisit retrieval quality before loosening the error threshold.
- If production sampling shows the severity-weighted rate breaching the bound for two consecutive weeks, then the pre-agreed remediation — rollback, tighter routing, or scope reduction — triggers automatically.

### Sources

- [Ji et al., Survey of Hallucination in Natural Language Generation](https://arxiv.org/abs/2202.03629)
- [NIST AI 600-1, Artificial Intelligence Risk Management Framework: Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

zero is not achievable; bounded, measured, contained is

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around zero is not achievable; bounded, measured, contained is: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Reframe: define hallucination classes (unsupported claim, wrong citation, stale fact) with severity; measure each on their golden set. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to zero is not achievable; bounded, measured, contained is; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Thresholds per use case: internal draft tolerates more than customer-facing or regulated output; abstention/'I don't know' counts as success. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove zero is not achievable; bounded, measured, contained is and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Setting a hallucination threshold”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is zero is not achievable; bounded, measured, contained is. I would start by reframe: define hallucination classes (unsupported claim, wrong citation, stale fact) with severity; measure each on their golden set. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

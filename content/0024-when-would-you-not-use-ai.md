---
title: When would you NOT use AI?
group: AI Product Manager
order: 24
---
# When would you NOT use AI?

> Category: Product sense · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

When would you deliberately not use AI in a product, even if it is feasible and fashionable?

## Solution

### Points

- Deterministic logic wins when rules are stable and correctness is binary: billing, permissions, compliance calculations.
- AI loses when error cost × error rate exceeds value, latency budget is tiny, or data cannot leave the boundary.
- Accountability: if a human must sign the decision, AI can draft/assist but not decide — design for that honestly.
- Cost: at high volume, a classifier/rules engine at 1/100th cost with 98% of quality is the right product call.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “When would you NOT use AI?”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — deterministic wins: correctness, cost, accountability — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Is the rule stable and correctness binary?
(billing, permissions, compliance calculation)
   | yes                         | no
   v                             v
Deterministic logic        Error cost x error rate > value?
                           Latency tiny? Data must stay put?
                              | yes            | no
                              v                v
                         Rules / classifier   AI, with human
                         (1/100th cost)       signing decisions
                                              AI drafts only
```

## Deep dive — derivations, edge cases and decision rules

The disciplined way to decline AI is to compare error structures, not fashions. Deterministic logic fails loudly and reproducibly: the same input yields the same wrong output, which can be found, fixed and regression-tested. A model fails probabilistically and contextually, so correctness becomes a rate to be monitored forever, with drift when inputs, prompts or checkpoints change. Where rules are stable and correctness is binary — tax calculation, permission checks, billing arithmetic, eligibility thresholds — paying that monitoring tax buys nothing. Where inputs are messy language, images or judgement under ambiguity, deterministic systems cannot express the task at all, and a managed error rate is the price of capability. The PM skill is locating the boundary inside one product, often using AI to interpret and draft while deterministic code decides and executes.

Compare total cost per decision over volume $N$:

$$C_{\text{AI}} = N\left(c_{\text{infer}} + e_{\text{AI}} c_{\text{err}} + c_{\text{review}}\right) + C_{\text{eval/monitor}}, \qquad C_{\text{rules}} = N\left(c_{\text{run}} + e_{\text{rules}} c_{\text{err}}\right) + C_{\text{maintain}}$$

AI wins only when its accuracy or capability advantage, valued through lower $e$ or tasks rules cannot do, exceeds inference, review and perpetual evaluation costs. Latency and data-boundary constraints act as vetoes before arithmetic: a $50$-millisecond budget or a prohibition on data leaving a VPC can disqualify a model whose spreadsheet looks attractive. Accountability is another veto class; if a named human must sign a regulatory filing, AI may prepare evidence but the decision architecture must keep the human genuinely deciding, not rubber-stamping at machine speed.

Hypothetical sensitivity example: an invoice-field extraction step runs $N=2{,}000{,}000$ documents monthly. Rules plus OCR cost $c_{\text{run}}=\$0.002$ with error rate $3\%$; an LLM costs $c_{\text{infer}}=\$0.03$ with error rate $1.2\%$; each error costs $c_{\text{err}}=\$1.50$ in correction. Rules cost per document: $0.002+0.03(1.50)=\$0.047$, monthly $\$94{,}000$. LLM: $0.03+0.012(1.50)=\$0.048$, monthly $\$96{,}000$, before evaluation overhead — a wash despite better accuracy. Break-even error cost solves $0.002+0.03c=0.03+0.012c$, giving $c=0.028/0.018\approx\$1.56$; above that AI wins, below it rules win. Sensitivity: routing only the $15\%$ of documents where rules report low confidence to the LLM captures most error reduction at $15\%$ of inference spend, typically dominating either pure approach — the hybrid is often the real answer interviewers reward.

Edge cases: a fashionable chatbot replacing a working form usually adds latency, ambiguity and accessibility problems while removing structured data quality. Conversely, refusing AI for free-text triage because rules feel safer can entrench a brittle keyword system with worse hidden error. Interviewers may probe small-data regimes where a classifier or even a lookup table beats a foundation model on cost and auditability. Another probe is future-proofing: if model costs fall tenfold, revisit the arithmetic, but keep vetoes about accountability and data boundaries until those constraints themselves change.

Decision rules: if correctness is binary and rules are stable, then build deterministic logic; if error cost times error rate exceeds value created, then do not automate the decision; if a human must sign, then AI drafts and evidences but never decides alone. If a hybrid router captures most benefit at a fraction of cost, then ship the hybrid and say why purity lost.

Hybrid architectures deserve a named pattern in your answer: model interprets, code decides, human owns exceptions. A model may extract fields from a messy email, classify urgency or draft a response, while deterministic validation checks amounts, permissions and policy before anything executes. This pattern captures most of the capability where ambiguity lives and keeps auditability where consequences live. Interviewers probing whether you are anti-AI should hear that you are pro-boundary: the question is never AI or not, but which sub-decision earns probabilistic treatment.

### Sources

- Retrieval-augmented generation paper: https://arxiv.org/abs/2005.11401
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

deterministic wins: correctness, cost, accountability

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around deterministic wins: correctness, cost, accountability: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Deterministic logic wins when rules are stable and correctness is binary: billing, permissions, compliance calculations. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to deterministic wins: correctness, cost, accountability; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: AI loses when error cost × error rate exceeds value, latency budget is tiny, or data cannot leave the boundary. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove deterministic wins: correctness, cost, accountability, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “When would you NOT use AI?”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is deterministic wins: correctness, cost, accountability. I would start by deterministic logic wins when rules are stable and correctness is binary: billing, permissions, compliance calculations. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

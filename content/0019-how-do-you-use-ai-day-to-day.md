---
title: How do you use AI day to day?
group: AI Product Manager
order: 19
---
# How do you use AI day to day?

> Category: Behavioural / AI fluency · Difficulty: medium · Company: Reported across many loops · Status: multi-source reported · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

How do you personally use AI in your work every day? Give concrete workflows, and where you deliberately do not use it.

## Solution

### Points

- Concrete workflows with artefacts: research synthesis, PRD drafting, data exploration, prototype building, meeting prep — show prompts/outputs you can describe.
- Judgement: verification habits (source-checking, evals on your own outputs), where AI misled you and what changed.
- Non-use: decisions needing accountability, sensitive data, relationships — naming limits signals maturity.
- Tie to role: how your usage informs product intuition (latency, failure modes, cost) rather than productivity theatre.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “How do you use AI day to day?”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — specific, honest, workflow-level AI use — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Deep dive — derivations, edge cases and decision rules

This behavioural question is secretly a calibration test: the interviewer is estimating whether your claimed AI fluency survives contact with verification cost. Every workflow you name has a gross time saving and a checking tax, and mature users can say where the tax exceeds the saving. Drafting a PRD from your own notes is cheap to verify because you hold the source of truth; synthesising unfamiliar research is expensive to verify because each citation, number and causal claim must be reopened. So the honest unit of analysis is not prompts per day but net verified output per hour, decomposed by task risk. Candidates who describe only generation sound like they have automated the easy half of knowledge work and outsourced judgement to a model that cannot be accountable for it.

A useful personal accounting identity is

$$T_{\text{net}} = T_{\text{manual}} - (T_{\text{prompt}} + T_{\text{generate}} + T_{\text{verify}} + p_{\text{err}} T_{\text{rework}})$$

where $p_{\text{err}}$ is the probability an undetected error survives checking and $T_{\text{rework}}$ is the downstream cost when it surfaces in a review, a customer call or production. Workflows are worth keeping only when $T_{\text{net}}>0$ at your actual verification standard, not at the standard you wish you had time for. This framing also explains deliberate non-use: personnel decisions, sensitive customer data and relationship messages carry high $T_{\text{rework}}$ and accountability that cannot be delegated, so even a fluent draft can be net negative once trust is priced in.

Hypothetical sensitivity example: a weekly competitor brief takes $T_{\text{manual}}=180$ minutes. With AI, prompting and generation take $25$ minutes and verification of sources takes $70$ minutes, leaving gross saving $85$ minutes. Suppose $p_{\text{err}}=10\%$ that a material claim is wrong despite checking, and rework plus credibility repair costs $300$ minutes when it happens; expected rework is $0.10 \times 300=30$ minutes, so $T_{\text{net}}=180-(25+70+30)=55$ minutes saved. Break-even error probability is $85/300\approx28\%$; above that the workflow destroys value. Sensitivity: if verification is skipped to save time, $p_{\text{err}}$ plausibly rises to $35\%$, expected rework becomes $105$ minutes, and net saving collapses to $180-(25+0+105)=50$ minutes on paper while tail risk worsens — the exact trap behind impressive demos and embarrassing reviews.

Edge cases interviewers probe: a time AI misled you, where the strong answer names the failure mechanism, such as fabricated citations, stale training knowledge presented as current pricing, or sycophantic agreement with a flawed premise in your prompt. Asked whether you paste customer data into consumer tools, answer with data-boundary habits, approved enterprise tools and redaction, not improvisation. Asked how this changes product intuition, connect personal friction to roadmap insight: latency shapes whether a copilot is used mid-meeting, provenance links determine whether synthesis is trusted, and undo determines whether agentic actions feel safe.

Decision rules: if you cannot verify an output faster than producing it, then do not delegate that task; if the output will be quoted externally, then every number gets a primary source or is deleted; if a workflow saves time three weeks running with no rework, then template and share it; if it produces one material error, then tighten verification before blaming the model. Naming one workflow you abandoned is stronger evidence of judgement than listing ten you adopted.

Keep a small personal eval set for your highest-frequency workflow — ten past briefs, PRDs or analyses with known-good outputs — and rerun it when models or prompts change, exactly as you would for a product feature. That habit converts anecdotes about a model feeling smarter into evidence, and it gives you a concrete artefact to describe when an interviewer asks how you know your workflow actually improved rather than merely changed. It also surfaces silent regressions in tone, citation discipline or structure before a stakeholder does.

### Sources

- GPT-3 paper: https://arxiv.org/abs/2005.14165
- InstructGPT paper: https://arxiv.org/abs/2203.02155

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

specific, honest, workflow-level AI use

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Concrete workflows with artefacts: research synthesis, PRD drafting, data exploration, prototype building, meeting prep — show prompts/outputs you can describe. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to specific, honest, workflow-level AI use; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Judgement: verification habits (source-checking, evals on your own outputs), where AI misled you and what changed. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Non-use: decisions needing accountability, sensitive data, relationships — naming limits signals maturity. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove specific, honest, workflow-level AI use, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Listing tools instead of workflows and outcomes.
- Claiming 10× productivity with no evidence.
- No mention of verification or failure — reads as hype.

## Spoken Closing

“To close: the core of this is specific, honest, workflow-level AI use. I would start by concrete workflows with artefacts: research synthesis, PRD drafting, data exploration, prototype building, meeting prep — show prompts/outputs you can describe. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

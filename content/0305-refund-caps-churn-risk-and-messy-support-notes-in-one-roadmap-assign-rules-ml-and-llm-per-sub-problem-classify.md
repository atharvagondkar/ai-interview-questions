---
title: 'Refund caps, churn risk and messy support notes in one roadmap: assign rules, ML and LLM per sub-problem, classify the EU AI Act tier, and defend what you would not build'
group: Forward Deployed PM
order: 305
---

# Refund caps, churn risk and messy support notes in one roadmap: assign rules, ML and LLM per sub-problem, classify the EU AI Act tier, and defend what you would not build

> Category: Approach selection / regulatory tiering · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Built from the AI feature marble-run sweep (seed Bhavishya Bharadwaj, 2026-12-28; creator claims author-claimed/unverified). Hypothetical numbers labelled. EU dates: Annex III high-risk duties 2 Dec 2027, Annex I 2 Aug 2028, earlier duties already apply. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

A client roadmap bundles three asks into one 'AI feature': enforce refund caps and eligibility, flag customers at churn risk for a retention offer, and summarise messy free-text support notes into structured case fields — plus a stretch goal of letting the system issue refunds autonomously. The client operates in the EU. Decompose the bundle, assign each sub-problem to rules, classical ML, a bare LLM, RAG, tools, workflow or agent, classify the EU AI Act tier for each piece with correct application dates, sequence what you would ship first, and defend what you would not build at all.

## Angle

Unbundle first: each sub-problem has a different simplest sufficient system and a different regulatory tier; the roadmap error is buying one AI feature for three different problems and discovering the tier after the architecture

## Model solution — key points

- Refund caps and eligibility are rules, full stop: exact, auditable, explainability-critical limits belong in deterministic code with hard caps enforced outside any prompt, in permissions and downstream payment systems that reject over-cap actions. An LLM may explain a decision; it must never be the mechanism that enforces it. This ships first — fastest value, lowest risk, and it becomes the guardrail every later rung sits inside.

- Churn-risk flagging is classical ML if labelled history exists: prediction from structured historical features (usage, billing, support contacts) with precision/recall chosen by error cost — a false flag wastes a retention offer, a missed churner loses revenue — plus drift monitoring and a feedback loop that does not train on its own interventions naively. If labelled data is thin, ship rules-based heuristics first and instrument for ML; do not substitute an LLM's vibes for a calibrated score.

- Messy support-note summarisation into structured fields is a bare LLM with structured output and validation: transform provided text, no RAG unless the fields must be grounded in changing policy documents, no agent because the steps are known. Eval on real notes with field-level accuracy, abstain/route-to-human on low confidence, and keep the original note linked so every extracted field is auditable.

- Autonomous refund issuance is the piece to refuse or defer as specified: it composes LLM judgement with an irreversible money-moving side effect. The defensible version is tools-plus-workflow with human approval above a cap, deterministic eligibility checks before and after, step/spend limits, and a full audit trail — an agent only if step choice is genuinely dynamic, which a refund process is not. Say plainly what evidence would change your mind.

- Classify EU tiers per piece, with dates: a support-note summariser is likely transparency/minimal-risk territory (Article 50 disclosure where users interact with AI, marking of generated content); churn scoring for retention offers needs a careful Annex III check (it is not automatically high-risk, but profiling and targeted offers raise GDPR/ePrivacy and fairness duties regardless); anything scoring creditworthiness or access to essential services would be Annex III high-risk. After the Digital Omnibus, Chapter III high-risk duties apply 2 Dec 2027 for Annex III and 2 Aug 2028 for Annex I embedded systems, while prohibitions and AI literacy (2 Feb 2025), GPAI/governance (2 Aug 2025) and general application including Article 50 transparency (2 Aug 2026) already apply — never say the Act starts Dec 2027. Classification is a design input now because logging, oversight and documentation have long lead times and grandfathering turns on first placing on market plus no significant design change.

- Sequence by value per unit of risk: rules engine first (weeks, deterministic, auditable), note summarisation second behind eval gates and human review of low-confidence extractions, churn ML third once labels and intervention logging exist, autonomous issuance last or never. Each rung earns the next with measured evidence: rule coverage plateau, labelled-data volume, extraction accuracy by field, precision at the operating threshold.

- Price the whole task, not the demo: cost per completed case including retries, tool calls and human correction; the metric tree from quality to verified completion to retained revenue; and the send-back gates that return each piece to build if its slice floors or cost ceiling breach.

## Diagram

```text
Bundle unbundled per sub-problem:
  refund caps/eligibility -> RULES in code (hard cap, downstream rejects)
  churn risk -> ML on labelled history (precision/recall by error cost)
  messy notes -> bare LLM structured extraction (+validation, human routing)
  policy grounding -> RAG cited-or-abstain | issuing refund -> TOOL + approval
  known dispute process -> WORKFLOW | dynamic investigation -> AGENT (limits)
  EU tier per piece: Art.50 now | Annex III 2 Dec 2027 | Annex I 2 Aug 2028
```

## Worked example

Hypothetical worked example (all numbers hypothetical): the bundle is unbundled into three ships. Ship 1, rules: refund cap and eligibility checks in code, hypothetical 100% deterministic enforcement, audit log per decision, live in 3 weeks. Ship 2, LLM extraction: structured fields from support notes, field-level accuracy 94% on 400 real notes with 8% routed to humans on low confidence, cost 0.06 currency units per note including retries. Ship 3, churn ML: gradient-boosted model on 24 months of labelled history, precision 0.42 at recall 0.60 at the chosen threshold — chosen because a wasted retention offer costs far less than a missed save — with intervention logging so retraining does not learn that flagged customers never churn. Refused as specified: autonomous refund issuance; counter-offer is one-click human approval above a small cap with deterministic pre/post checks. EU classification documented per piece: summariser transparency duties now, churn model Annex III check recorded with counsel, no high-risk piece in the bundle as scoped — and if scope creeps toward credit decisions, the 2 Dec 2027 Annex III duties and evidence pipeline enter the roadmap immediately, not in 2027.

## Alternates

- **LLM-first churn scoring.** Only as a stopgap when no labelled history exists and notes contain the signal: extract structured features with an LLM, then train ML on them. Wrong as the steady state — uncalibrated, expensive per score, and impossible to precision/recall-tune honestly.

- **Full agent for the whole bundle.** Almost never here: the process steps are known, side effects are money-moving, and determinism is a feature. Revisit only if case handling becomes genuinely open-ended investigation across systems, and even then keep caps and approvals outside the agent.

## Traps

- Solving refund caps with prompt instructions: a cap the model can talk itself out of is not a cap; enforcement belongs in code and downstream systems.

- Calling churn prediction an LLM task because it is in the AI roadmap, skipping labelled data, calibration and precision/recall economics.

- Adding RAG or an agent to note summarisation when transforming provided text with structured output and validation is sufficient.

- Classifying the whole bundle as one EU tier instead of per piece, or saying the AI Act starts Dec 2027 when bans, GPAI and transparency duties already apply and Annex I is 2 Aug 2028.

- Building autonomous refund issuance because the demo works, without approval thresholds, deterministic checks, audit trail and a priced cost per completed case.

## Follow-ups

**1. The client insists the churn model is high-risk under the EU AI Act. How do you resolve it?**

Walk Annex III categories against the actual use (retention offers vs credit/employment/essential-services access), document the classification with counsel, and design to the stricter standard where cheap (logging, oversight, bias checks) while the determination is made. Dates: Annex III duties 2 Dec 2027 if it is high-risk; transparency/GDPR duties already apply either way.

**2. Labelled churn data exists but only for customers who received offers. What breaks?**

Selection/intervention bias: outcomes are observed under treatment, so the model learns offer response, not churn risk. Log interventions, hold out a control group, use uplift thinking, and validate on untreated cohorts before trusting precision/recall.

**3. Note extraction accuracy is 94% overall but 70% on the refund-reason field. Ship?**

Slice floors: the refund-reason field drives money decisions, so it gets its own floor and human routing below confidence; ship the fields that pass, keep the failing field human-entered or human-confirmed, and add its failures to the eval set.

**4. When would you climb from workflow to agent in this roadmap?**

When traces show step choice is genuinely dynamic — open-ended investigation across systems with unpredictable tool sequences — and the value beats loop cost and failure surface. Known processes stay workflows; caps, approvals and audit stay outside either way.

**5. The client wants one vendor AI platform for all three pieces. How do you respond?**

Separate the buying decision from the architecture: a platform can host rules, ML and LLM pieces, but contracts and evals stay per piece with per-piece tiers, floors and exit options. Refuse a bundle that makes the deterministic piece depend on a probabilistic one.

**6. What would make you revisit autonomous refund issuance?**

Evidence: deterministic eligibility proven over volume, extraction/judgement accuracy on the riskiest slices clearing pre-agreed floors, fraud/abuse precision-recall priced, approval-queue data showing humans rubber-stamp below a threshold, and regulatory classification documented. Then a capped, audited, reversible pilot — not a launch.

## Rubric (/100)

| Criterion | Points |
|---|---:|

| Correct rung per sub-problem (rules caps, ML churn, bare-LLM extraction) with escalation criteria | 25 |

| EU tier classification per piece with correct Annex III/I dates and already-applicable duties | 20 |

| Refusal/deferral of autonomous issuance with defensible counter-design (approval, caps, audit) | 15 |

| Eval and precision/recall economics per piece, slice floors, human routing | 15 |

| Sequencing by value/risk and whole-task unit economics | 15 |

| Client communication: unbundling, vendor bundle, what evidence changes the answer | 10 |

## Closing

I would unbundle the roadmap before building anything. Refund caps are rules enforced in code. Churn risk is calibrated ML on labelled history, or heuristics until labels exist. Messy notes are a bare LLM with structured output, validation and human routing. Autonomous refund issuance is the piece I would not build as specified — approval above a cap, deterministic checks, audit trail. Each piece gets its own EU tier with correct dates: transparency duties already apply, Annex III high-risk duties land 2 Dec 2027 and Annex I 2 Aug 2028 if scope ever reaches them. Ship in order of value per unit of risk, and let measured evidence — not the demo — earn each climb up the ladder.

## Sources

- Practice-style question built from the AI feature marble-run sweep: Bhavishya Bharadwaj seed, 2026-12-28, plus rules-vs-ML/LLM ladder creator posts (claims author-claimed/unverified) and primary EU sources. No company attribution. — https://lnkd.in/p/dFNWYjDy

- Regulation (EU) 2026/1744 (Digital Omnibus on AI) — https://eur-lex.europa.eu/legal-content/EN-ES/TXT/?uri=CELEX:32026R1744

- European Commission, AI Act high-risk guidelines — https://digital-strategy.ec.europa.eu/en/policies/guidelines-ai-high-risk-systems

- Anthropic, Define success criteria and build evaluations — https://platform.claude.com/docs/en/test-and-evaluate/develop-tests

- Google for Developers, Measuring success — https://developers.google.com/machine-learning/managing-ml-projects/success

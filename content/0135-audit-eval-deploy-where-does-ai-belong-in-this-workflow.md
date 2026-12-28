---
title: Audit, eval, deploy: where does AI belong in this workflow?
group: Forward Deployed PM
order: 135
---
# Audit, eval, deploy: where does AI belong in this workflow?

> Category: Discovery / strategy · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

A client wants AI 'everywhere' in a core workflow. Walk through your audit: how do you map the workflow and its exceptions, decide where AI belongs and where plain software or humans win, eval before deploying, and sequence the rollout?

## Angle

Judgment before building: exception mapping and AI-vs-software triage as the FDPM audit.

## Model solution — key points

- Audit the real workflow, not the documented one: shadow operators, collect the exceptions (the 20% of cases eating 80% of time), and map each step's inputs, decision, owner and failure cost.
- Triage every step three ways: deterministic software (rules, lookups, calculations — never pay model prices or accept model variance), AI (unstructured input, judgement under ambiguity, drafting/classification with verifiable output), human (accountability, relationships, irreversible or regulated decisions).
- Score AI candidates on value × feasibility × risk: volume, minutes/errors saved, data availability, verifiability of output, blast radius when wrong. The best first deployment is rarely the most impressive demo.
- Eval before deploy: build the test set from audited real cases including exceptions, set the bar per step, and require the AI step to beat the current human/software baseline on that set — not on vendor benchmarks.
- Sequence deployment by trust: read-only assistance → draft-and-approve → auto-execute low-risk tiers, with rollback and human override at every stage.
- Re-audit after launch: exception mix shifts once easy cases automate; measure where human time actually went and re-triage — the audit is a loop, not a kickoff artefact.

## Worked example

Claims workflow, 14 steps audited. Triage: 6 steps plain software (status lookups, limit checks), 5 AI (document extraction, classification, draft responses — all citation-checked), 3 human (coverage disputes, large payouts, complaints). First deploy: extraction+classification in draft-and-approve; cycle time -38% in 6 weeks, error rate flat. Two 'AI everywhere' steps were dropped because a lookup table did them perfectly.

## Alternates — when each wins

- **Single-step wedge** — Audit one painful step deeply instead of the whole workflow when trust/time is short.
- **Software-only modernisation** — When triage shows rules/integration win: sell that, keep AI for the steps that earn it.

## Common traps

- Automating the documented workflow while exceptions — where cost lives — stay unmapped.
- Using AI for deterministic steps, importing variance and cost for zero benefit.
- Deploying before an eval set from real cases exists; vendor benchmarks don't know this client's exceptions.
- No human tier for irreversible/regulated decisions, discovered at audit or incident time.

## Follow-ups

- **Client exec insists on an agent for a step you triaged as rules. Response?** — Show the eval/cost comparison on their cases; offer the agent where judgement is real; let evidence arbitrate.
- **Exceptions are undocumented tribal knowledge. How do you capture them?** — Shadow + case sampling + operator interviews; turn exceptions into labelled eval cases as you find them.
- **How do you price the audit itself?** — Fixed-scope, time-boxed, deliverable = triage map + eval baseline + sequenced plan; it de-risks the build contract for both sides.
- **AI step beats baseline on average but fails one regulated slice. Deploy?** — Slice-gated rollout: exclude that slice to humans, fix or fence it; averages don't satisfy regulators.
- **Operators fear the audit is headcount reduction. How do you run it?** — Transparency on purpose, operators as co-designers, measure time redeployed to exception work — adoption depends on it.
- **When does the audit conclude 'don't build'?** — Value < cost/risk, data unusable, or process fix dominates — deliver that verdict with evidence; credibility compounds.

## Closing (60–90 seconds)

Audit the exceptions, triage AI vs software vs human step by step, eval on real cases, then deploy in trust stages. Judgment about where AI doesn't belong is half the job.

## Source

Paraphrased from: Greg Isenberg (LinkedIn): FDE episode — three stages business reality, judgment, building; audit→eval→deployment, where AI belongs/doesn't (curated concept, practice prompt built from it) — [source post](https://www.linkedin.com/feed/update/urn:li:ugcPost:7485052429634461696)

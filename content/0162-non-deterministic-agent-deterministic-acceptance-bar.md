---
title: Non-deterministic agent, deterministic acceptance bar
group: Forward Deployed PM
order: 162
---
# Non-deterministic agent, deterministic acceptance bar

> Category: Evals / reliability · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

You're deploying an agentic system whose outputs vary run to run. The client — reasonably — wants a reliability guarantee before production. How do you define acceptance for a non-deterministic system: eval suites, thresholds, monitoring and the conversation about what can and cannot be promised?

## Angle

Turning variance into a contract: distributions, thresholds and monitoring instead of false certainty.

## Model solution — key points

- Reframe the guarantee: for non-deterministic systems you contract on distributions and guardrails, not identical outputs — e.g. '≥92% task success on the agreed eval suite, zero tolerance class defined, human approval above risk tier X, monitored weekly with rollback triggers.'
- Build the eval suite from the client's real cases, sliced by risk: routine, edge, adversarial, regulated. Include repeat-run variance measurement (same input, N runs) so instability itself is a tracked metric, not a surprise.
- Set thresholds per slice with the client: average performance can pass while a high-risk slice fails — acceptance is per-slice, with the zero-tolerance behaviours (data leakage, unauthorised action, fabricated citation) gated deterministically in code, not by model goodwill.
- Reduce variance where it matters: temperature/seed controls where available, structured outputs, retrieval grounding with citations, deterministic validation of actions, and self-consistency checks only where their cost is justified.
- Production monitoring as part of acceptance: sampled live evals, drift alerts on success/escalation rates, incident definition and response agreed in advance, model/version change protocol (re-run suite, shadow, staged rollout).
- Have the honesty conversation early: what the system will still get wrong, how a human catches it, and what that residual risk costs vs the manual baseline — clients renew on calibrated trust, not on overpromised certainty.

## Worked example

Agent handling IT tickets: acceptance suite 500 real tickets, 5 runs each. Task success 93% ±1.2%, but password-reset slice shows 4% policy-violating suggestions. Fix: deterministic policy gate + human approval for that slice; re-test 0 violations in 2,500 runs, success 92.4%. Contract: per-slice thresholds, weekly sampled monitoring, rollback if success <90% two weeks running. Client signs because the failure mode is fenced, not denied.

## Alternates — when each wins

- **Deterministic core, AI edges** — Shrink the non-deterministic surface: rules for decisions, AI for language/extraction only.
- **Human-in-loop permanently** — For regulated slices, permanent approval is the correct architecture, not a temporary crutch.

## Common traps

- Promising deterministic behaviour from a probabilistic system to win the signature.
- One blended accuracy number hiding a failing high-risk slice.
- Eval suite of synthetic happy-path cases with no variance measurement.
- No monitoring/rollback agreement, so first drift becomes a trust-ending surprise.

## Follow-ups

- **Client legal wants a hard SLA with penalties. Negotiate how?** — SLA on monitored metrics + response/rollback duties, carve-outs for client data changes; never penalty-back a single output.
- **Eval suite passes, production fails on new case types. System response?** — Live sampling catches drift, new cases enter the suite, slice thresholds re-agreed — suite is a living contract.
- **Variance is low but consistently wrong on one slice. Better or worse?** — Worse in one way: systematic error scales silently; slice metrics and audits exist precisely for this.
- **How much human review until trust is earned?** — Start high on high-risk tiers, relax by measured slice performance with client sign-off at each step.
- **Model provider deprecates your version mid-contract. Protocol?** — Pinned versions, candidate re-eval on frozen suite, shadow comparison, staged cutover — agreed before it happens.
- **Explain non-determinism to a non-technical exec in one minute.** — Analogy + numbers: 'like a strong new hire — right 93% unaided, checked on the risky 7%, supervised weekly.'

## Closing (60–90 seconds)

I don't promise identical outputs; I promise measured distributions, deterministic fences on the unforgivable failures, and monitoring with rollback. That's an acceptance bar both sides can sign.

## Source

Paraphrased from: Atlassian FDPM role spec (LinkedIn job post): principal FDPM — transformation/product/AI-builder role, agentic architectures, eval suites, non-deterministic reliability (role spec, practice prompt built from it) — [source post](https://www.linkedin.com/jobs/view/principal-forward-deployed-product-manager-at-atlassian-4503140394)

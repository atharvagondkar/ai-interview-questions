---
title: Defining a model redline you will not cross
group: AI Product Manager
order: 146
---
# Defining a model redline you will not cross

> Category: Trust / ethics · Difficulty: very hard · Company: Anthropic (author-labelled, unverified) · Status: unverified claim

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Define a 'redline' for a frontier model: a capability or behaviour boundary that, if crossed, changes what you would ship or allow. How do you choose it, measure it and act on it?

## Angle

A redline is a pre-commitment: observable threshold, measurement method and consequence, decided before you are tempted to rationalise.

## Model solution — key points

- Pick a harm-relevant, observable behaviour (e.g. materially assisting wrongdoing, deceptive self-preservation in evals, uncontrolled replication attempts) — not a vague vibe like 'too smart'.
- Operationalise it: eval tasks, scoring rubric, who runs them (internal vs independent), and how you handle eval gaming or sandbagging.
- Set the threshold and the consequence together: pause deployment, restrict access tier, add monitoring, notify partners/regulators — graded, not binary theatre.
- Separate capability redlines (what it can do) from deployment redlines (who can use it, with what tools/data) because mitigations differ.
- Pre-commit decision rights and timelines so a launch deadline cannot quietly move the line; document dissent and review cadence.
- Communicate externally at the right altitude: enough for trust and accountability without publishing a roadmap for evasion.

## Worked example

Illustrative structure: 'If independent evals show the model can complete multi-step intrusion tasks above X success rate without human help, we restrict tool-using deployment to vetted customers and require enhanced monitoring until mitigations re-test below X.'

## Alternates — when each wins

- **Deployment-tier redline** — Restrict who/tools rather than halting everything, when risk is access-dependent.
- **Behavioural redline** — Focus on deception/manipulation behaviours when raw capability is dual-use and broadly beneficial.

## Common traps

- Naming a redline with no measurement or no consequence.
- Choosing a threshold you cannot detect until after wide deployment.
- Letting commercial pressure redefine the line retroactively.
- Publishing exact eval items, inviting overfitting and evasion.

## Follow-ups

- **Capability jumps between eval cycles — then what?** — Trigger-based re-evaluation on capability-relevant training/tool changes, plus staged access so surprises are contained.
- **Internal evals say safe, external researchers disagree?** — Independent replication path and a pause rule while a credible disagreement is unresolved.
- **Redline crossed but mitigations exist?** — Ship only the mitigated configuration, re-test the exact deployed system, and keep the restriction until evidence changes.
- **How does this differ from acceptable-use policy?** — Policy governs users; a redline governs your own deployment decision even for allowed users.
- **What if competitors cross it first?** — State your reasoning and competitive cost honestly; a redline you abandon under pressure was marketing.
- **Who can grant an exception?** — Named body, written rationale, time-boxed, with compensating controls — never an informal launch-meeting nod.

## Closing (60–90 seconds)

A redline only matters if it is measurable, pre-committed and costly to ignore — otherwise it is a slogan. I would define the behaviour, the eval, the threshold and the consequence as one package.

## Source

Paraphrased from: Aakash Gupta (LinkedIn post claiming common reported technical questions at named labs; company attribution is the author's, unverified; paraphrased) — [source post](https://www.linkedin.com/posts/aagupta_nvidia-openai-and-anthropic-all-share-one-activity-7487241284529815552-Kqkb)

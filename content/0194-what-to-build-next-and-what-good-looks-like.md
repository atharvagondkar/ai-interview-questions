---
title: What to build next, and what good looks like
group: Forward Deployed PM
order: 194
---
# What to build next, and what good looks like

> Category: Discovery / pilot design · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

You're the forward deployed PM embedded with a client whose AI pilot works in demos but stalls before production. You own two decisions: what to build next, and what 'good' looks like. How do you make both, with whom, and how do you unstick the pilot?

## Angle

The FDPM core: prioritisation plus acceptance definition, inside the client's reality.

## Model solution — key points

- Diagnose the stall before prescribing: pilots stall on data access, permissions/security review, unclear owner, no agreed success metric, workflow misfit, or eval bar nobody defined. Each has a different unstick move; 'build more features' fixes none of them.
- Define 'good' as a contract, not a vibe: target users, workflow moment, quality bar (accuracy/faithfulness/latency) on a named eval set, adoption metric, and the business outcome — agreed with the economic buyer and the operators who'll live with it, in writing.
- Decide what to build next by constraint, not by request list: the smallest slice that removes the binding constraint to production (often integration, permissions or eval harness — not model quality) and produces evidence for the next decision.
- Sequence evidence: shadow mode → assisted mode with human approval → expanded autonomy, each gated by the agreed bar. Production is earned in stages the client can audit.
- Run the room: weekly decision cadence with buyer, operators, IT/security and your engineering counterpart; a visible decision log so 'what good looks like' doesn't drift between meetings.
- Protect the platform signal: separate client-specific asks from reusable product gaps, log both, and be explicit with the client about which bucket their request sits in and what that means for timeline.

## Worked example

Pilot demo accuracy 94%, stalled 3 months. Diagnosis: no security review started, success metric undefined, operators never consulted. Reset: agreed bar (≥90% precision on 300-case eval set, operator override <15%, cycle time -30%), build-next = SSO/permissions + eval harness (not the requested new feature), shadow mode in 3 weeks, assisted production in 7. Stall was governance, not technology.

## Alternates — when each wins

- **Narrower production slice** — Shrink scope to one team/workflow that can reach production, expand on evidence.
- **Paid discovery reset** — When stall is fundamental misalignment: re-contract scope/bar before more building.

## Common traps

- Treating a governance/ownership stall as a feature gap and building more demo.
- Letting 'good' stay implicit until renewal, when buyer and builder discover different definitions.
- Prioritising the loudest stakeholder's request over the binding production constraint.
- Promising autonomy levels the eval evidence hasn't earned yet.

## Follow-ups

- **Buyer and operators define 'good' differently. Whose bar wins?** — Both, explicitly: buyer outcome metric + operator workflow metric; surface the tension early, design the pilot to measure both.
- **Client wants the roadmap feature, you need the eval harness. How do you sell it?** — Tie harness to their sign-off safety: 'this is how you know it's safe to expand' — evidence as risk reduction, with a date for their feature.
- **Pilot hits quality bar but adoption is 20%. Next build?** — Workflow/UX/trust investigation before model work; sit with non-users, find the friction, fix that slice.
- **How do you say no to a custom build the contract implies?** — Bucket it (config vs custom vs platform), price the trade-off in time, offer the nearest reusable alternative, document the decision.
- **When do you recommend killing the pilot?** — Bar unreachable with available data/access, owner absent, or outcome value < running cost — with evidence and a salvage plan.
- **What do you report upward to your own product org?** — Reusable gaps with frequency across accounts, deployment friction themes, eval patterns — signal, not anecdotes.

## Closing (60–90 seconds)

My two decisions stay linked: what we build next is whatever removes the constraint to the 'good' we agreed in writing. Pilots stall on governance more than models — I fix the binding constraint first.

## Source

Paraphrased from: Qi Han Wong (LinkedIn): FDPM at Ode, ex-Google — FDPM defines/ships AI product that doesn't exist yet alongside client team; owns what to build next and what good looks like; why AI pilots stall before production (curated concept, practice prompt built from it) — [source post](https://www.linkedin.com/posts/qi-han-wong-34955261_today-i-recorded-an-episode-of-the-intentional-activity-7531162544258985984-E6Ar)

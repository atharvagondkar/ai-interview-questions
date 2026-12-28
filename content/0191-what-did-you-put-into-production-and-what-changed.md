---
title: What did you put into production, and what changed?
group: Forward Deployed Engineering
order: 191
---
# What did you put into production, and what changed?

> Category: Behavioural / impact · Difficulty: medium · Company: — · Status: interviewer-published

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Tell me about something you put into production — not a demo, not a pilot that quietly died. What was live, who used it, what measurably changed because of it, and how do you know?

## Angle

Production proof with a baseline: the FDE hiring manager's filter for demo-only experience.

## Model solution — key points

- Pick the example with a baseline and an owner: what the workflow cost before (time, errors, money, risk), who signed off on production, and who used it daily — names/roles beat adjectives.
- Describe production honestly: real data, real users, real failure modes. What you broke on purpose before launch (accuracy, exceptions, security, cost) and what still broke after.
- Quantify the change and the measurement method: before/after on the same metric, over what period, with what confounders — and what you did to rule out 'it would have improved anyway'.
- Adoption evidence: usage vs eligible users, repeat use, what happened when you weren't in the room. A system only its builder operates is not production.
- Ownership after launch: monitoring, on-call, who could change/roll back, and how the customer/team runs it now without you.
- What you'd do differently: the scoping, eval or stakeholder mistake you'd not repeat — production experience shows in the regrets, not just the wins.

## Worked example

Answer shape: 'Invoice-matching automation live for a 40-person AP team, 8 months. Baseline: 11 min/invoice, 4.1% mismatch escapes. Agreed baseline with finance lead before building; shadow mode 3 weeks; production with human approval above a value threshold. Result: 3.5 min/invoice, escapes 1.2%, measured over 12 weeks vs the same months prior year; 92% of invoices flow through it weekly without me touching it. Biggest miss: exception taxonomy too coarse, fixed in month two.'

## Alternates — when each wins

- **Internal production system** — Internal users + real stakes count; frame baseline/adoption the same way.
- **Production-adjacent honesty** — If nothing fully shipped: say so, give the closest evidence (shadow mode, beta users) and the gap plan.

## Common traps

- Pilot/demo dressed as production — interviewers probe users, duration and ownership until it collapses.
- Impact claims with no baseline or measurement method.
- Team achievement with your personal contribution left vague.
- No failure or regret; production without incidents is a story, not a record.

## Follow-ups

- **Usage dropped after launch. What did you do?** — Diagnose workflow fit vs trust vs training; instrument funnel; fix the top friction with users in the room.
- **How did you get sign-off from a sceptical owner?** — Baseline agreement, shadow-mode evidence, reversible rollout, kill criteria agreed in advance.
- **What did production cost to run, and who paid?** — Infra/model/support cost per outcome vs value; cost surprises kill renewals.
- **Tell me about a production system you killed. Why?** — Sunset criteria, honest post-mortem, what replaced it — judgement includes stopping.
- **How did you handle the first serious incident?** — Detection, communication to users/owner, fix, guardrail added, blameless write-up.
- **What part of this would not transfer to our customers?** — Context differences named plainly; what you'd re-validate in discovery here.

## Closing (60–90 seconds)

Baseline agreed, real users, measured change, still running without me. That's my definition of production — and I'll hold my work here to the same bar.

## Source

Paraphrased from: Nilesh Thakker (LinkedIn): FDE interviewer lens — key question 'what did you put into production, and what changed because of it?'; watch work/agree baseline, build on real data, break it, production with owner sign-off, measure use vs baseline — [source post](https://www.linkedin.com/posts/nileshthakker_earlier-this-week-i-wrote-for-gcc-leaders-activity-7536633351106035712-SW6e)

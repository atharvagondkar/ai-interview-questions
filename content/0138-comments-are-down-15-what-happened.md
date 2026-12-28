---
title: Comments are down 15%: what happened?
group: Product Manager
order: 138
---
# Comments are down 15%: what happened?

> Category: Metrics / RCA · Difficulty: medium · Company: Discord (author research claim, unverified) · Status: unverified claim

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

A community product's comments dropped 15% over two weeks. How do you find out what happened and decide what to do?

## Angle

Decompose before theorising: volume = viewers × comment rate × comments per commenter, sliced by segment and surface.

## Model solution — key points

- Validate the data first: tracking changes, bot/spam filtering, definition changes, app-release timing and seasonality or external events.
- Decompose the drop: fewer viewers, lower comment conversion, or fewer comments per commenter — each points to a different cause.
- Slice by platform, geography, community size, new vs returning users, and content type to find where the drop concentrates.
- Correlate with changes: ranking/feed updates, notification changes, moderation policy, UI friction (comment box moved, login wall).
- Talk to users and moderators in affected segments; check whether quality improved while quantity fell (spam removal can be good).
- Decide response by cause: rollback, fix friction, or accept a quality-improving drop — with a guardrail metric for healthy discussion.

## Worked example

Illustrative: if viewers are flat, comment conversion fell only on Android after a release that buried the comment box, that is friction, not community decay — fix placement, do not launch an engagement campaign.

## Alternates — when each wins

- **Quality-first reset** — Accept lower volume if healthy-discussion metrics and retention improve.
- **Prompt-led recovery** — If supply of comment-worthy content fell, fix content prompts/ranking, not the comment box.

## Common traps

- Jumping to a growth campaign before validating tracking and decomposition.
- Treating all comment volume as good, ignoring spam/toxicity mix.
- Averaging across segments and missing a concentrated platform bug.
- Confusing correlation with a launch and causation without a holdout or slice check.

## Follow-ups

- **Drop is only in large communities?** — Moderation/ranking dynamics differ by size; investigate thread visibility and reply notifications there.
- **Comments down but watch/read time up?** — Possible substitution to passive consumption; decide which behaviour the product values.
- **How do you test a fix?** — Experiment on affected segment with comment quality guardrails, not just volume.
- **Bot purge caused the drop — celebrate or worry?** — Report human-only trend separately; align stakeholders on healthy volume.
- **New-user comments down, veterans flat?** — Onboarding/first-comment friction or intimidation; design low-stakes first contributions.
- **When do you escalate as an incident?** — Sudden, concentrated, release-correlated drops with error signals — treat as bug until proven otherwise.

## Closing (60–90 seconds)

I would validate, decompose and slice before theorising, separate healthy from spam volume, and fix the specific cause — friction, ranking, moderation or mix — rather than chasing the headline number.

## Source

Paraphrased from: Aakash Gupta (LinkedIn post claiming research across 30 companies' PM case questions; company attribution unverified; paraphrased) — [source post](https://www.linkedin.com/posts/all-30-companies-i-researched-ask-pm-case-activity-7425508621503070208-HcNl)

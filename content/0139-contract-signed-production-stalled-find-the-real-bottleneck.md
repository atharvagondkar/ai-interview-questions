---
title: Contract signed, production stalled: find the real bottleneck
group: Forward Deployed PM
order: 139
---
# Contract signed, production stalled: find the real bottleneck

> Category: Deployment / execution · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

An enterprise deployment is contracted and staffed, but months in, nothing is in production. As the FDPM owning contract-to-production, how do you diagnose whether the bottleneck is integration, security, change management, product gaps or execution — and what do you do in the first two weeks?

## Angle

Bottleneck diagnosis across technical, security and organisational layers — with a two-week plan.

## Model solution — key points

- Build the production critical path explicitly: data access → integration → security/compliance approval → eval acceptance → user onboarding → go-live owner. Mark where each item actually sits and who owns it on both sides; stalls hide in unowned handoffs.
- Interview for blockers separately: client IT/security, operators, economic buyer, your own engineers. Each group names a different bottleneck; the pattern of disagreement is itself diagnostic.
- Classify the bottleneck honestly: execution (our delivery), platform (product can't do it yet), client-side (access/approvals/ownership), or commercial (scope/contract mismatch). Misclassification burns quarters — e.g. building features against a security-review stall.
- First two weeks: publish the critical path with owners/dates, unblock the longest-lead item first (usually security/data access — start it day one), ship one visible production-adjacent win (shadow mode, read-only integration), and set a weekly decision forum with escalation rights.
- Renegotiate scope to a production slice if the contracted whole can't land: one department/workflow live beats everything 80% done; document what moves to phase two and what it costs.
- Feed the platform signal home: which product gaps caused client-side workarounds, quantified across accounts, so the next deployment doesn't stall at the same place.

## Worked example

Stalled 4 months, blamed on 'model quality'. Critical-path audit: model was fine; security review never submitted (no owner), data access pending a client architect who'd left, operators untrained. Two weeks: named owners both sides, security packet submitted, read-only shadow integration live, weekly forum with buyer. Production slice live week 9. Bottleneck was ownership, not engineering.

## Alternates — when each wins

- **Production-slice renegotiation** — Shrink to the slice that can land this quarter; re-contract the rest.
- **Embedded rescue pod** — Time-boxed intensive embedding when trust/velocity must be rebuilt in person.

## Common traps

- Accepting the loudest explanation ('model quality') without mapping the critical path.
- Starting build work while longest-lead approvals (security, data) sit unstarted.
- No named owner on the client side for go-live — a stall guaranteed in advance.
- Keeping contracted scope whole while nothing reaches production.

## Follow-ups

- **Security review will take 90 days no matter what. Plan?** — Sequence everything else around it: shadow mode on synthetic/sample data, eval harness, training — arrive at approval ready to launch.
- **Bottleneck is a real platform gap. Tell the client what?** — Honest bucket + workaround cost + platform timeline confidence; never sell a roadmap date you don't control.
- **Client sponsor left; new sponsor is lukewarm. Rebuild how?** — Re-sell on their metrics, quick production slice win, new success contract — don't coast on the old sponsor's mandate.
- **Your own engineering capacity is the bottleneck. Escalate how?** — Quantified account risk + platform-signal value; trade scope before trading quality or dates silently.
- **Change management: operators actively resist. Moves?** — Co-design, champions, workflow-fit fixes, measure burden honestly; resistance is data about design, not defiance.
- **When do you recommend pausing/exiting the deployment?** — No owner, no access path, value case collapsed — with a written salvage/restart plan, early beats late.

## Closing (60–90 seconds)

I map the critical path, name the bottleneck class honestly, and unblock the longest lead first. Most stalls are ownership and approvals wearing a technical costume.

## Source

Paraphrased from: Scale FDPM role spec (LinkedIn job post): enterprise FDPM — contract-to-production ownership, integration/security/change management, platform signal vs execution bottleneck (role spec, practice prompt built from it) — [source post](https://www.linkedin.com/jobs/view/forward-deployed-product-manager-enterprise-at-scale-4385510587)

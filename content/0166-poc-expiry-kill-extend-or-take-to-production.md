---
title: POC expiry: kill, extend, or take to production?
group: Forward Deployed PM
order: 166
---
# POC expiry: kill, extend, or take to production?

> Category: Pilot design / commercial · Difficulty: medium · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

A proof of concept has run its course and the client wants 'a few more weeks' — again. As FDPM, how do you run the POC-expiry decision: what evidence decides kill vs extend vs production, how do you price an extension, and how do you keep POCs from becoming unpaid production?

## Angle

POC discipline: pre-agreed expiry criteria, evidence-based decision, extension as a priced choice.

## Model solution — key points

- Set expiry terms at POC start, not at expiry: duration, success bar on named eval/usage metrics, production decision date, decision owner on the client side, and what happens to data/integrations on kill. A POC without a decision date is a hobby.
- Judge on production evidence, not demo applause: quality on real cases, integration depth (real systems vs sandbox), operator adoption, security/compliance path, unit economics at scale. Score each explicitly at expiry.
- Diagnose why extension is requested: genuine missing evidence (name the experiment and its end date), client indecision (no owner/budget), or scope creep (new use cases). Each gets a different answer; only the first earns time.
- Price extensions: paid extension, narrowed scope, or conversion credit toward production contract — free extensions train clients that POCs are free production and burn your deployment capacity.
- Production path as a plan, not a hope: hardening list (permissions, monitoring, eval gates, support model), owners, dates, commercial terms — presented at the expiry meeting so 'yes' is executable immediately.
- Kill cleanly when criteria fail: documented learnings, data return/deletion, door left open with the specific condition that would restart it. A clean kill protects reputation better than a zombie POC.

## Worked example

6-week POC, bar: ≥90% precision on 300 real cases, 15 active operators, security review submitted. Expiry: precision 92%, operators 9, security not submitted (client owner changed). Decision: 3-week paid extension scoped only to operator onboarding + security packet, production contract signed contingent on both; feature requests parked to phase two. Extension bought evidence, not time.

## Alternates — when each wins

- **Paid pilot instead of POC** — Charge from day one with production intent; filters seriousness, funds deployment properly.
- **Production-slice first** — Skip POC: smallest real production deployment with rollback — evidence and value from week one.

## Common traps

- Letting POCs drift with rolling free extensions and no decision owner.
- Judging expiry on demo quality instead of production evidence (integration, adoption, compliance).
- Accepting scope creep as the reason for extension without re-pricing.
- No kill criteria, so zombie POCs consume the deployment team indefinitely.

## Follow-ups

- **POC exceeds bar but budget freezes. Options?** — Paid maintenance mode, phased production slice within budget, or scheduled restart with evidence preserved — not free limbo.
- **Client uses POC in production quietly. Response?** — Surface it warmly and firmly: usage data, risk of unsupported production, convert to contract with hardening plan.
- **Your own sales team wants the extension free to save the deal. Internal move?** — Quantify deployment capacity cost and precedent; trade scope/duration, protect the expiry discipline.
- **Evidence is mixed: quality great, adoption poor. Verdict?** — Adoption is production evidence; extend only for a named workflow/UX experiment or kill — model quality alone doesn't ship.
- **How many POCs should an FDPM run concurrently?** — Capacity math with expiry dates staggered; each POC needs decision-owner time, not just engineering.
- **Kill decision angers the champion who sponsored it. Handle how?** — Evidence-based write-up, credit for learnings, restart conditions, champion armed for internal conversation.

## Closing (60–90 seconds)

Expiry is a decision meeting with pre-agreed evidence, not a negotiation for more free time. Kill, extend for a named experiment at a price, or go to production on a plan — those are the options.

## Source

Paraphrased from: Navneet Singh (LinkedIn): Cursor FDE/software factories, POC expiry, deployment gap, wiring agents to real systems/codebases (curated concept, practice prompt built from it) — [source post](https://www.linkedin.com/posts/navneetsinghlall_cursor-enterpriseai-aiengineering-activity-7478666419715522561-3kxN)

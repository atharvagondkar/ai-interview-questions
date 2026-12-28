---
title: Custom build for one account or productise for all?
group: Forward Deployed PM
order: 141
---
# Custom build for one account or productise for all?

> Category: Product strategy / deployment · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

A strategic client asks for a custom capability. Building it wins the renewal; productising it helps every account but takes longer; configuring around it is ugly but fast. As FDPM — pitching, scoping, configuring, sometimes custom-building — how do you decide, and how do you turn deployments into a playbook?

## Angle

The custom-vs-productise decision, priced in maintenance and signal, not just delivery speed.

## Model solution — key points

- Interrogate the request to the underlying job: clients ask for features, but the reusable unit is usually the workflow outcome. Three accounts asking differently for the same job is a product signal; one account's idiosyncratic process is a custom candidate.
- Price all three options fully: configure (fast, ugly, support burden), custom build (renewal win, permanent maintenance + upgrade friction), productise (slow now, compounding value, roadmap displacement). Include who maintains it in year two — the cost nobody quotes.
- Decide with explicit criteria: frequency across accounts, strategic value of this account, reversibility, security/compliance surface, and whether custom code can live behind a config/extension seam instead of forking the core.
- If custom: time-box it, isolate it behind interfaces, contract the maintenance/upgrade terms, and set a review date to productise or retire. Custom without an exit becomes legacy with a customer attached.
- If productise: sell the client the interim (config/workaround + early access), commit to problem and bar rather than date, and use this deployment as the design partner — their eval cases become the product's acceptance tests.
- Codify the playbook either way: scoping questions, config templates, eval sets, rollout checklist, objection handling — so the next FDPM starts from your deployment, not from zero.

## Worked example

Client demands custom approval routing. Audit: 4 other accounts asked variants of the same job. Decision: productise a configurable routing engine (6 weeks) with config workaround live in 1 week for this client; their 200 historical cases become the acceptance eval set. Renewal signed on the workaround + design-partner status; next three deployments configure routing in days instead of custom builds.

## Alternates — when each wins

- **Partner/SI-built custom** — When a systems integrator can own the custom layer on your extension points.
- **Paid professional-services scope** — Price custom as services with maintenance terms, separating product roadmap from account delivery.

## Common traps

- Saying yes to custom to win the quarter, silently mortgaging every future upgrade.
- Productising one client's idiosyncrasy and burdening all accounts with it.
- Quoting build cost without maintenance, support and upgrade-friction cost.
- Letting deployment knowledge stay in one FDPM's head instead of a playbook.

## Follow-ups

- **Client threatens churn unless custom ships in 3 weeks. Move?** — Isolated custom behind a seam + contractual exit/productise review; protect the core, price the exception visibly.
- **How do you gather cross-account signal without betraying confidences?** — Anonymised pattern log: job, frequency, workaround cost — never client data or identity in product discussions.
- **Config workaround is so ugly operators hate it. Still ship?** — Only with an expiry and a named replacement path; ugly-but-temporary beats beautiful-but-never if trust is managed.
- **Who decides custom vs productise — you or core PM?** — FDPM brings account evidence and recommendation; core PM owns roadmap; escalation path agreed before the client hears promises.
- **Playbook nobody uses — how do you make it real?** — Build it from live deployments, keep it checklist-short, update it in the weekly deployment review, measure reuse.
- **Custom build succeeded and now every client wants it. Next step?** — Productise from proven demand, migrate custom instances, retire forks on a published schedule.

## Closing (60–90 seconds)

Configure if you can, customise behind a seam if you must, productise when the pattern repeats — and write the playbook every time. The decision is priced over years, not the renewal week.

## Source

Paraphrased from: Fin FDPM role spec (LinkedIn job post): staff FDPM — pitch/demo/scope/configure/custom development, playbook building from deployments (role spec, practice prompt built from it) — [source post](https://www.linkedin.com/jobs/view/staff-forward-deployed-product-manager-at-fin-4506301099)

---
title: Requirement flips mid-build: adapt the solution without restarting
group: Forward Deployed Engineering
order: 176
---
# Requirement flips mid-build: adapt the solution without restarting

> Category: Coding / adaptability · Difficulty: hard · Company: Google · Status: unverified claim

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Halfway through building a solution with an AI coding assistant, the requirement changes — new constraint, different output, an extra system to integrate. How do you adapt without throwing away working code, keep the AI assistant from silently breaking what already works, and re-verify the whole thing?

## Angle

Change management at coding speed: isolate the delta, protect invariants with tests, direct the AI.

## Model solution — key points

- Restate the delta precisely before touching code: what changed, what explicitly did not, and which existing behaviours are now wrong vs merely incomplete. Most mid-build chaos comes from coding against a fuzzy new requirement.
- Localise the impact: map the change to modules/interfaces; if the design has clean seams (parsing vs logic vs output), the flip touches one seam. If it touches everything, say so and refactor the seam first — that's the honest FDE move.
- Freeze current behaviour with tests before changing anything: characterisation tests on the parts that must survive, so the AI assistant's edits get caught the moment they regress something.
- Direct the AI in small, verifiable steps: one change per prompt, diff reviewed before accepting, no 'rewrite the file' leaps. The assistant proposes; you own the architecture and the merge decision.
- Re-verify end-to-end against both requirement versions: new cases for the changed behaviour, old suite for everything else, plus one manual run on realistic customer-shaped data.
- Communicate the cost of the change plainly: what it invalidates, what it delays, what new risk it introduces — in the interview and on site, the stakeholder who flipped the requirement needs the trade-off, not just a yes.

## Worked example

Mid-build, output flips from CSV summary to per-record API posts with rate limits. Parsing and core logic untouched (seam held); new sink module with batching + retry replaces the CSV writer, ~120 lines changed of 600. Characterisation tests catch the assistant quietly dropping a dedupe rule during the edit; diff review rejects that hunk. Total adaptation 25 minutes vs an estimated half-day rewrite.

## Alternates — when each wins

- **Feature-flag both behaviours** — When old and new must coexist during customer transition: flag, dual-run, compare outputs, then retire.
- **Pause and re-scope** — When the flip reveals the original problem was misunderstood: a 30-minute discovery reset beats a fast wrong build.

## Common traps

- Accepting a full-file AI rewrite and losing working, tested behaviour in the churn.
- Coding the new requirement before restating it — building the wrong delta fast.
- No regression tests, so 'adapted' quietly means 'broke something else'.
- Saying yes to the change with no statement of cost, risk or what slips.

## Follow-ups

- **The change invalidates your core data model. Restart or migrate?** — Estimate both honestly; migrate behind an adapter if the logic survives, restart the model layer only — rarely the whole solution.
- **AI assistant keeps reintroducing a bug you fixed. How do you control it?** — Pin the invariant in a test and in the prompt/context, smaller diffs, reject-and-reprompt with the failing test attached.
- **Requirement flips twice more in the same session. Pattern?** — Stop and surface it: the requirement isn't stable; propose a configurable seam or a discovery pause instead of chasing flips.
- **How do you keep speed without skipping verification under time pressure?** — Automate the checks (tests, lint, types) so verification is seconds; cut scope, not verification.
- **Customer stakeholder demands the change live in the room. What do you show?** — Working slice behind a flag, explicit list of what's not yet verified, and the date it will be — demo honesty builds trust.
- **What do you document after a mid-build flip?** — Decision log: old requirement, new requirement, what changed, what was deliberately not changed — future maintainers and auditors thank you.

## Closing (60–90 seconds)

Restate the delta, localise it to a seam, freeze what must survive with tests, and make the AI work in small reviewed diffs. Adapting fast is a discipline, not a vibe.

## Source

Paraphrased from: Aced (formerly Exponent) LinkedIn post, 2026-12-11: claimed Google FDE question — adapt solution when requirement changes mid-session (vibe coding) (Aced's claim, unverified) — [source post](https://www.linkedin.com/posts/aced-io_interviewprep-google-forwarddeployedengineer-activity-7537261240734105600-a9pn)

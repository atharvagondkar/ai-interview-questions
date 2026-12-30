---
title: 'Walk me through your best portfolio project in four answers: what and why, prototype and validate, how you know it works, and whether it makes economic sense to scale'
group: AI Product Manager
order: 303
---
# Walk me through your best portfolio project in four answers: what and why, prototype and validate, how you know it works, and whether it makes economic sense to scale

> Category: Portfolio proof / four-question rubric · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Seed/sample claims author-claimed/unverified; hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

An interviewer gives you fifteen minutes on your strongest portfolio project and structures it with four questions: What should we build and why? Can you prototype and validate it yourself? How do you know the AI system actually works? Does it make economic sense to scale it? Most candidates demo features for twelve minutes and improvise the rest. Structure the walkthrough so each answer carries evidence, name what a weak answer to each question sounds like, and show how you would grade your own project before the interview.

## Angle

the demo is one quarter of the proof: problem evidence, validation that changed the build, measured quality against pre-written criteria, and cost per successful task at volume — graded honestly, weakest answer first

## Model solution — key points

- Answer one, what and why: user, problem evidence, why AI rather than a deterministic feature, why now, and what you deliberately did not build. Weak version: a technology in search of a user, with market-size adjectives instead of observed pain. Strong version: a named workflow, evidence of its cost today, and a scope cut that shows judgment about the riskiest assumption.
- Answer two, prototype and validate: the working artefact, scoped to the riskiest assumption first, put in front of users or realistic data, and — the part candidates skip — what changed because of validation. A prototype that never changed after contact with users is a demo, not validation. State who used it, what they did, and which feature died as a result.
- Answer three, how you know it works: eval criteria written before results, a dataset whose construction you can defend (golden cases, edge and adversarial cases, escalation cases), a baseline comparison, and a failure taxonomy with real examples and severities. Weak version: 'accuracy looked good' on cherry-picked prompts. Strong version: pass thresholds, slice results, the three failures that matter most, and the guardrail or human-in-the-loop design where a wrong answer costs something.
- Answer four, economic sense at scale: cost per successful task, not cost per token — model and tool calls, retries, escalation and human review included — plus latency budget, sensitivity at 10x and 100x volume, who pays, and what breaks first. Weak version: token price times a guessed volume. Strong version: a small table with assumptions labelled, the routing/caching/tiering lever you would pull first, and the volume at which the design must change.
- Grade yourself before the interview on a 0-3 scale per question — absent, asserted, evidenced, evidenced with failure analysis — and require no zero before calling the project portfolio-ready. Prepare the weakest answer first, because loops probe there; an honest limitations section scores as judgment, while discovered limitations score as concealment.
- Close by connecting the four answers into one decision: given the validation, the measured quality and the economics, would you ship, iterate or kill — and what single measurement would change that call. That closing decision is what separates a builder story from a product story, and it is the answer the four questions were building toward.

## Diagram

```text
Q1 what/why -> Q2 prototype/validate -> Q3 works (evals) -> Q4 economics at scale
        grade 0-3 each, no zero -> ship / iterate / kill + flip measurement
```

## Worked example

Hypothetical numbers, labelled as such: a support-copilot project reports a 200-case eval set, 82% task success against a 61% baseline prompt, top failure slice 'policy exception handling' at 9% of cases routed to humans, and cost per successful task of a hypothetical $0.14 including retries and review, rising to $0.19 at 100x volume before routing changes. Every figure invented; the shape — criteria, baseline, failure slice, cost per success with assumptions — is the lesson.

## Alternates

- **Lead with the live demo and let questions pull the rest.** Wins with a genuinely impressive artefact and a product-sense loop; loses when the loop grades eval and economics explicitly, because unprepared answers there read as absence.
- **Present three smaller projects instead of one deep one.** Wins for breadth across role families; loses the before/after, failure-analysis and economics depth that a single four-question walkthrough proves.

## Traps

- Demoing features for most of the time and improvising validation, evals and economics.
- Reporting accuracy with no dataset construction, baseline or pass threshold.
- Quoting cost per token instead of cost per successful task including retries and review.
- A validation story where nothing changed after user contact.
- Hiding limitations until the interviewer finds them.

## Follow-ups

**1. Your eval set is only 50 cases. Defend it?** Defend construction over size: golden, edge, adversarial and escalation coverage, criteria written first, and the decision the set can and cannot support at that N.
**2. Users loved the prototype but evals are mediocre. Ship?** Separate delight from correctness: find which slices fail, what a wrong answer costs there, and gate shipping on the high-cost slices, not the average.
**3. Cost per successful task doubles at 100x. Response?** Show the sensitivity table, name the first lever (routing, caching, tiering, retry caps) and the volume where architecture, not tuning, must change.
**4. What did you deliberately not build?** Name the cut, the assumption it protected, and what evidence would bring it back — scope judgment is part of answer one.
**5. Which failure example do you show first?** The highest-severity realistic one, with its guardrail or escalation path; cherry-picked successes convince nobody who runs evals.
**6. Ship, iterate or kill — decide now.** Decide from the four answers, state the threshold that would flip the call, and name the next measurement you would run.

## Rubric (/100)

- What/why: problem evidence, why AI, scope judgment: 20
- Prototype-and-validate: artefact, users, what changed: 20
- Works: criteria-first evals, baseline, failure taxonomy: 25
- Economics: cost per successful task, scale sensitivity: 20
- Self-grading, limitations, closing ship/iterate/kill decision: 15

## Closing answer

I structure the walkthrough as four answers, because the demo is only one quarter of the proof. What and why: the user, the observed cost of the problem, why AI, and what I deliberately cut. Prototype and validate: the artefact scoped to the riskiest assumption, who used it, and what changed because they did. How I know it works: criteria written before results, a defensible eval set, a baseline, and the failure slices that matter with their guardrails. Economic sense: cost per successful task including retries and human review, latency budget, and what breaks first at a hundred times the volume. I grade each answer before the interview, prepare the weakest first, and close with a ship, iterate or kill decision and the measurement that would flip it.

## Sources

- Seed post, Diana Mag-Jean, 2026-12-24 — https://lnkd.in/p/d5XvhYWV (author sample, no N; author-claimed/unverified)
- EquationX Learn, counted census of 33 lab PM postings, 2026-11-10 — https://learn.equationx.ai/guides/ai-lab-pm-skills

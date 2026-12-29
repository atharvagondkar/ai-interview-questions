---
title: 'Your AI feature demos perfectly and leadership wants to launch next week: walk the five gates — problem fit, PRD pass mark and spend cap, eval evidence, irreversible-action protection, staged rollout — and say what sends it back at each gate'
group: AI Product Manager
order: 304
---

# Your AI feature demos perfectly and leadership wants to launch next week: walk the five gates — problem fit, PRD pass mark and spend cap, eval evidence, irreversible-action protection, staged rollout — and say what sends it back at each gate

> Category: AI launch gates / send-back criteria · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Built from the AI feature marble-run sweep (seed Bhavishya Bharadwaj, 2026-12-28; creator claims author-claimed/unverified). Hypothetical numbers labelled. EU dates: Annex III high-risk duties 2 Dec 2027, Annex I 2 Aug 2028, earlier duties already apply. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

You own an AI feature that demos flawlessly on curated examples. Leadership wants a full launch next week. There is no written pass mark, evals are a few dozen hand-picked cases scored by the team that built it, the feature can take actions users cannot easily undo, and nobody has priced a completed task including retries and human correction. Walk the five gates you would put between this demo and launch — problem fit, PRD pass mark and spend cap, eval evidence, irreversible-action protection, staged rollout — and at each gate state the evidence you require, the named owner who can say no, and exactly what result sends the feature back to build, narrows its scope, or kills it.

## Angle

A demo is a sample from the best slice; a launch decision needs pre-agreed gates with evidence, floors and owners, where failing a gate returns the feature to build with a named fix — the alternative to launch-on-hope is not delay, it is a cheaper failure

## Model solution — key points

- Gate 1, problem fit: is AI the right tool for each sub-problem, or do rules/ML/workflow redesign solve part of it deterministically? Split the feature: exact limits and eligibility as code, labelled prediction as ML, messy language as LLM. Classify the EU AI Act tier now, with correct dates: Annex III high-risk duties apply 2 Dec 2027 and Annex I embedded 2 Aug 2028 after the Digital Omnibus, but prohibitions, GPAI and Article 50 transparency duties already apply — never say the Act starts Dec 2027. Send-back: a sub-problem with a deterministic solution being solved probabilistically, or a high-risk classification nobody has priced into the roadmap.

- Gate 2, PRD pass mark and spend cap, written before the eval is run: golden and adversarial cases, slice floors on the highest-risk slices (not just aggregate pass rate), zero tolerance categories, a cost ceiling per completed task including tokens, retrieval, tool calls, retries and human correction, and a named owner empowered to say no. The pass mark is a PM risk/UX decision; if the PM does not set it, engineering sets it by default under deadline. Send-back: no numeric bar, a bar set after seeing results, or unit economics that only work at demo volume.

- Gate 3, eval evidence: cases sourced from real tickets/logs/calls, not brainstorming; failures ranked by impact, not frequency; cheapest-first grading (code checks, then LLM judge with rubric, then human), with the judge calibrated against human labels and checked for position/verbosity/self-preference bias; error analysis by bucket (retrieval, reasoning, formatting, hallucination, bias) rather than one score; precision/recall chosen by which error is expensive. Same frozen set rerun on every prompt/model/code change. Send-back: aggregate pass hiding a failing high-risk slice, uncalibrated judge, or a failure bucket with no owner and no fix.

- Gate 4, protect users: human-in-the-loop before irreversible or expensive side effects, hard caps enforced in code/permissions/downstream systems rather than the prompt, agent step/tool/spend limits, input and output guardrails, and abstain/fallback on low confidence as designed behaviour whose abstentions become labelled eval cases. Reversible by default; irreversible needs approval with full context. Send-back: any path where the model can move money, delete, send or commit beyond a cap without a deterministic check or human approval.

- Gate 5, staged rollout: dogfood, then shadow on real traffic (measures drift/latency/cost, not human reaction), then a small canary held long enough for slow-burn failures, then staged ramp with pre-written promotion and rollback criteria (quality by slice, error rate, p95 latency, cost per completed task, negative-feedback spike), rollback as a config flip with a maintained fallback. Corrections from production become new eval cases — the flywheel is a gate input, not a slogan. Send-back: canary breach of any pre-agreed trigger, or promotion argued from anecdotes instead of the criteria written at Gate 2.

- Make the whole-task metric tree the scoreboard every gate reads: eligible volume x adoption x verified completion x value, with abstention, escalation, retries and human correction as visible branches, so quality, completion and business outcome cannot drift apart unnoticed. Distinguish input metrics the team controls weekly from output metrics it only observes.

- Handle the leadership pressure explicitly: offer the fastest safe path (narrow scope to the slice that passes, ship behind flags to a canary, parallelise the missing evidence), price the cost of a public failure versus a two-week gate, and record any override with its owner and expiry. A gate that can be waived silently is decoration; a recorded override is a decision.

## Diagram

```text
Demo passes curated slice -> Gate 1 problem fit (rules/ML/LLM split, EU tier+dates)
  -> Gate 2 pass mark + spend cap per completed task (owner can say no)
  -> Gate 3 eval evidence (real cases, slice floors, calibrated judge, error buckets)
  -> Gate 4 protect (HITL irreversible, code caps, abstain) 
  -> Gate 5 dogfood -> shadow -> canary -> ramp (promotion/rollback triggers)
  any gate fails -> send back with named fix | narrow scope | kill; corrections -> evals
```

## Worked example

Hypothetical worked example (all numbers hypothetical): a support-resolution assistant demos at 96% on 50 curated cases. Gate 2 sets the bar first: at least 90% verified resolution on 300 real cases, zero category-A failures (wrong refund promise), cost at most 0.40 currency units per completed task including retries and human correction. Gate 3 on real cases finds 84% overall but 61% on billing disputes, judge-human agreement only 78% before calibration, and cost 0.63 per completed task once retries (mean 1.8 attempts) and a 22% human-correction rate are counted. Verdict: send back, not kill — narrow launch scope to password/account how-to intents that pass at 93% with cost 0.21, keep billing behind human approval, fix the billing retrieval bucket, recalibrate the judge, and re-run the same frozen set. Canary at 2% with rollback if verified completion drops below 88% or cost per completed task exceeds 0.30 for two consecutive days. The demo was not lying; it was sampling the easiest slice.

## Alternates

- **Narrow-scope launch.** When one intent/slice passes every gate and the rest do not: ship the passing slice behind flags with the failing slices routed to humans, and let production corrections build the eval set for the next slice. Faster than waiting for the whole feature, safer than launching the whole feature.

- **Shadow-only launch.** When eval evidence is thin but real-traffic data is the missing input and the feature takes no irreversible action: run in shadow, compare against human outcomes, and promote only when shadow metrics clear the Gate 2 bar. Wrong choice if side effects are live or shadow data cannot measure the user outcome.

## Traps

- Treating the demo pass rate as launch evidence: curated cases sample the easiest slice and the builders scored their own work.

- Setting the pass mark after seeing eval results, or reporting only the aggregate while a high-risk slice fails underneath it.

- Pricing cost per query or per attempt instead of per verified completed task, hiding retries, tool calls and human correction.

- Guardrails written in the prompt instead of enforced in code, permissions and downstream systems that can actually reject an over-cap action.

- Saying the EU AI Act starts in Dec 2027: Annex III high-risk duties apply 2 Dec 2027 and Annex I 2 Aug 2028, but bans, GPAI and transparency duties already apply.

## Follow-ups

**1. Leadership overrides your gate and launches anyway. What do you do?**

Record the override with owner, rationale and expiry; shrink blast radius (flags, canary %, kill switch, human approval on irreversible paths); instrument the exact triggers that would force rollback; pre-draft the incident/comms plan. You cannot veto, but you can make the risk owned, bounded and reversible.

**2. Your eval passes but the canary shows users abandoning the feature. Which gate failed?**

Gate 2/3 measured output quality, not user outcome: the definition of done lacked the behaviour change, or cases came from tickets rather than real user phrasing. Add outcome metrics to the metric tree, sample real sessions, and check abstention/escalation branches — a correct-but-useless answer still fails the whole task.

**3. How do you set slice floors when you have no labelled data for the riskiest slice?**

Bootstrap from support tickets, call transcripts and human-handled cases; label a small high-impact set with domain experts; set a conservative floor with zero tolerance for category-A failures; run shadow/HITL to collect labels before widening scope. Absence of data is a reason to narrow, not to waive.

**4. The LLM judge agrees with humans 95% overall. Can you drop human review?**

Check agreement by slice and by failure category, not overall; check bias (verbosity, position, self-preference) and drift as judge model and product change; keep human sampling on high-impact slices and periodic recalibration. Aggregate agreement hides exactly the disagreements that matter.

**5. Cost per completed task is above the cap but quality is excellent. Ship, optimise, or kill?**

Decompose the cost: retries, tool calls, context size, model tier, human correction. Try model tiering, caching, structured output, retry policy and scope narrowing before killing; compare against value per completion in the metric tree. Ship only if margin per user survives at realistic volume, with a dated optimisation plan.

**6. A gate keeps sending the feature back and the team is demoralised. How do you keep gates from becoming bureaucracy?**

Every send-back must name the failing leaf, the evidence, the fix and the re-test — a gate is a routing decision, not a verdict on the team. Time-box fixes, celebrate narrow-scope ships, retire gates whose evidence is now automated, and review floors quarterly against production data.

## Rubric (/100)

| Criterion | Points |
|---|---:|

| Five gates with evidence, owner and send-back/narrow/kill criteria at each | 25 |

| Pass mark + spend cap per completed task (retries/tool calls/human correction), slice floors | 20 |

| Eval evidence: real cases, impact-ranked failures, calibrated judge, error buckets, precision/recall by error cost | 20 |

| Irreversible-action protection: HITL, code-enforced caps, abstain/fallback, agent limits | 15 |

| Staged rollout with promotion/rollback triggers and corrections-to-evals flywheel | 10 |

| EU tier with correct dates and handling leadership override pressure | 10 |

## Closing

I would not block the launch; I would make it earn its way through five gates with pre-agreed evidence. Problem fit first — rules where rules win, and the correct EU tier with correct dates. Then a written pass mark and spend cap per completed task, owned by someone who can say no. Eval evidence from real cases, sliced, with a calibrated judge and error buckets. Deterministic protection before anything irreversible. Then dogfood, shadow, canary and ramp against promotion and rollback criteria written before the data arrives. Anything that fails a gate goes back with a named fix or ships narrower — because the cheapest place for an AI feature to fail is before users see it.

## Sources

- Practice-style question built from the AI feature marble-run sweep: Bhavishya Bharadwaj seed, 2026-12-28, plus eval-first PRD / rollout creator posts (claims author-claimed/unverified). No company attribution. — https://lnkd.in/p/dFNWYjDy

- Regulation (EU) 2026/1744 (Digital Omnibus on AI) — https://eur-lex.europa.eu/legal-content/EN-ES/TXT/?uri=CELEX:32026R1744

- European Commission, AI Act high-risk guidelines — https://digital-strategy.ec.europa.eu/en/policies/guidelines-ai-high-risk-systems

- Anthropic, Define success criteria and build evaluations — https://platform.claude.com/docs/en/test-and-evaluate/develop-tests

- Google for Developers, Measuring success — https://developers.google.com/machine-learning/managing-ml-projects/success

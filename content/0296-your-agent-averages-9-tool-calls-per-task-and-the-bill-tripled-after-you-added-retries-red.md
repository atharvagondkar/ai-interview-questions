---
title: 'Your agent averages 9 tool calls per task and the bill tripled after you added retries: redesign the loop to cut cost without losing success rate'
group: AI Engineering
order: 296
---
# Your agent averages 9 tool calls per task and the bill tripled after you added retries: redesign the loop to cut cost without losing success rate

> Category: Agent cost / loop redesign · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Seed figures (85%/145K-to-22K/-80%) author-reported, unverified; hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Your production agent averages 9 tool calls per task. After the team added retries to raise reliability, the model bill roughly tripled while success rate barely moved. Redesign the loop to cut cost per successful task without losing success rate: where is the money actually going, what do you eliminate, what do you keep, and how do you prove quality held?

## Angle

a tool call is two model calls and retries replay a growing transcript, so step count and retry shape — not token price — are the levers: eliminate discovery steps by prefetch, flatten retries from structured state, keep the model only for judgment, gate on cost per successful task

## Model solution — key points

- Do the two-leg accounting first. Nine tool steps are roughly 18 model calls — decide plus interpret per step, transcript resent each leg, a long tool result paid again on every remaining leg. Instrument legs/task, input tokens per leg (cache-read vs uncached), steps/task distribution and retry-cost share. The bill tripled because retries append failed attempts and resend a bigger context each time: a snowball, not a pricing problem.
- Classify the 9 steps. Known-in-advance fetches (user record, order, permissions, config) are discovery loops: fetch deterministically in parallel code, distil, inject before call one — each deleted step saves both legs at full transcript length. Genuinely discovered steps stay as tools. Wrapper audit throughout: model calls that only fetch, format or validate become code; the model is kept only for judgment.
- Flatten the retries. Retry from structured state — goal, minimum facts, last error/feedback, previous prompt, attempt count — so per-attempt cost is constant. Route by error class: transient retries flat with backoff and idempotency keys; malformed output is prevented with structured outputs; tool misuse gets correction or escalation, not identical replay. Cap attempts, circuit-break, escalate to stronger model or human. Never drop user corrections, evidence or side-effect receipts.
- Combine what remains. Independent calls batch in one turn and share a decide leg; independent sub-tasks combine into one call where failure coupling is acceptable (the seed's FR+ES example, author-reported); composite tools replace chatty sequences. Distil tool results deterministically before they enter context, so a large raw payload is paid once, not on every subsequent leg.
- Caching and routing are complements, not substitutes. Caching cheapens the repeated prefix but removes neither leg nor step; compaction can raise billed cost by breaking the prefix cache. Measure billed cost, not token count — tokens can fall while the bill rises. Route mechanical legs to cheaper models only after step elimination, counting escalation rate.
- Prove success held. Metric: cost per successful task, with labelled trajectory evals — success rate, steps/task, retry-cost share, per-class floors so hard tasks are not starved by caps. Shadow/canary against the old loop; ship only if cost per success falls while floors hold, with a per-task ceiling and labelled partials as backstop.
- Name the boundary. If the path genuinely branches on findings, the loop earns its cost; over-compiling removes adaptability. Target the predictable majority of steps, keep a budgeted loop for the exploratory remainder, and compile stable steps into code after traces prove stability.

## Diagram

```text
9 tool steps = ~18 legs (decide+interpret each), transcript resent per leg
        |
classify steps: known-in-advance? --prefetch+inject--> legs deleted
        | genuinely discovered
        v
mechanical model calls -> deterministic code; model only for judgment
        |
failure -> flat retry from structured state (cap -> escalate)
        |
gate: cost per successful task + per-class success floors
```

## Worked example

Hypothetical numbers, labelled as such: 9 tool steps = 19 model calls averaging 6K input tokens; retries on 30% of tasks replay transcripts up to 25K tokens and triple the bill. Four fetches are known-in-advance and two model calls only reformat. Prefetch and inject the four, replace the wrappers with code, batch two independent calls, and make retries flat structured-state payloads capped at two attempts. Hypothetical result: legs/task fall 19 to 7, cost per successful task falls about 65%, labelled success holds. Percentages invented; the order — account in legs, eliminate discovery, flatten retries, then cache/route — is the lesson. Seed figures (85%, 145K to 22K) are author-reported, unverified.

## Alternates

- **Cheaper model + prompt caching everywhere, loop unchanged.** Wins as a quick complement when legs are already minimal and prefix reuse is high; loses as the main fix because step count and retry snowball — the multipliers — survive untouched.
- **Compile the whole agent into a deterministic pipeline.** Wins when inputs are structured and rules known (the seed/Arjun pattern, author-reported savings); loses when the path genuinely branches — then compile the stable steps and keep a budgeted loop for the rest.

## Traps

- Reaching for a cheaper model or aggressive caching first: both cheapen each leg while leaving 19 legs and a retry snowball intact.
- Counting tokens instead of billed cost per successful task — pruning can break the prefix cache and raise the bill while token count falls.
- Retrying by replaying the full transcript including failed attempts, so each attempt costs more than the last for identical work.
- Prefetching everything indiscriminately: over-fetch waste, stale data and ACL/privacy exposure; injection needs freshness and permission contracts.
- Cutting steps or capping retries with no labelled success floor, trading silent quality loss on hard tasks for a cheaper average.

## Follow-ups

**1. Why is one tool call two model calls, and when is it not?**
Decide leg emits the call, interpret leg reads the result, transcript resent both times. Parallel independent calls share a decide leg, and some harnesses batch interpretation — two legs is the budgeting default, not a law; measure your harness.

**2. What exactly goes in the flat retry payload, and what must never be dropped?**
Goal, structured state (minimum facts), last error/feedback, previous prompt, attempt count. Never drop user corrections, evidence already gathered, or side-effect receipts/idempotency keys — dropping those causes repeated side effects and amnesia loops.

**3. When does upfront injection lose to model-directed fetching?**
Open-ended exploration where most prefetched context would be irrelevant, data too volatile for a freshness contract, or ACLs that depend on what the model asks. Prefetch wins for bounded, predictable, permission-checkable context.

**4. Tokens fell 40% after compaction but the bill rose. How?**
Removed tokens were cheap cache reads; compaction broke the prefix cache so remaining tokens billed at full/write rates, or routing shifted work to a larger model. Optimise billed cost per successful task, not token count.

**5. How do you stop a retry cap from hurting hard tasks specifically?**
Per-task-class success floors in evals, error-class routing (only transient failures consume the flat-retry budget), and escalation to stronger model/human instead of silent failure at the cap.

**6. When would you keep the full agent loop despite the cost?**
When the path depends on intermediate findings and rules are not known in advance. Budget it (step/cost ceilings, trajectory evals) rather than compiling away adaptability the product needs.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Two-leg accounting and retry-snowball diagnosis | 25 |
| Discovery elimination: prefetch/inject, wrapper audit | 25 |
| Flat retries: payload, error-class routing, caps/escalation | 20 |
| Combining/batching, cache-vs-billed-cost honesty | 15 |
| Quality proof: cost/success, per-class floors, canary | 15 |

## Closing

I would start with the accounting: nine tool calls is not nine model calls, it is roughly eighteen, because every step pays a decide leg and an interpret leg, each resending a growing transcript — and retries that replay that transcript, failed attempts included, are why the bill tripled. So I classify the steps: fetches the product already knows the answer to get prefetched deterministically and injected before the first call, model calls that only fetch or format become code, and the model stays only for judgment. Retries go flat — structured state, last error, attempt cap, escalation instead of replay. Caching and routing come after, as complements. And I gate the whole redesign on cost per successful task with per-class success floors, so cheaper never silently means worse for the users who needed the agent most.

## Sources

- Olivier St-Amand, 2026-12-28 — https://lnkd.in/p/dQHnbNnY (85%/145K-to-22K/-80% author-reported, unverified)
- Arjun Lagisetty — https://www.linkedin.com/posts/arjunlagisetty_ai-softwareengineering-agenticai-activity-7437362466260525056-zVqR (author-reported, unverified)
- Anthropic, Effective context engineering for AI agents — https://www.anthropic.com/research/effective-context-engineering-for-ai-agents

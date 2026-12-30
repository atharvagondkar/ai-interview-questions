---
title: 'Your answer engine''s citations look right but 8% don''t support the claim: metrics, launch gate and publisher fallout'
group: AI Product Manager
order: 321
---
# Your answer engine's citations look right but 8% don't support the claim: metrics, launch gate and publisher fallout

> Category: Answer engines / citation fidelity · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: triggered by a seed study list (Simranjeet Singh, 2026-12-29, https://lnkd.in/p/dXXiGcvG) naming Perplexity-style answer engines; copy flag — a near-identical list was posted earlier by Akshaya Panigrahi (2026-12-23), so the list is a circulating community list, opinion not curriculum. Perplexity's internal architecture is unpublished; teardown claims are author-inferred. The 8% figure is the hypothetical prompt premise. Hypothetical numbers labelled.

## Prompt

You PM an answer engine: synthesised answers with citations instead of link lists. An audit finds citations look convincing, but 8% do not actually support the claim they are attached to. Walk through: how you define and measure the problem, what launch gate you set, what you ship or roll back by query class, and how you handle publisher fallout when the unsupported claims are attributed to real sources.

## Angle

The strong answer treats citation fidelity as the product's core trust metric, measured per claim and sliced by query class — never pooled — and converts the audit into per-route launch decisions (synthesise, sources-first, abstain) plus a publisher remediation plan. Weak answers talk about "reducing hallucination" generically or propose a single groundedness score.

## Model solution — key points

- Define the metric precisely before reacting to the 8%. Split answers into atomic claims; for each cited claim, judge entailment: the cited passage supports it, is merely related, or contradicts/omits it. Report citation precision (share of citations entailing their claim), unsupported-claim rate (claims with no entailing citation), and severity weighting — an unsupported dosage, price, or date is not an unsupported background sentence. The 8% is meaningless until you know the denominator (citations? claims? answers with at least one bad citation?), the sampling frame, and the slice breakdown.
- Slice by query class and claim type. Expect concentration: prices/dates/numbers, breaking news, shopping, medical/legal-adjacent, and multi-hop synthesis usually carry the unsupported claims, while evergreen how-to is clean. A pooled 8% can be 2% evergreen and 20% shopping. Every decision that follows is per-route, so the measurement must be too. Include source-type slicing: syndicated copies counted as independent corroboration inflate apparent support.
- Diagnose causes before prescribing. Decorative citation (model attaches nearest passage), packing truncation (entailing sentence cut by token budget), stale source (page changed after indexing), syndication illusion (copies of one wrong source), and genuine model overreach (claim stronger than any source) each have different fixes: verification stage, passage-budget redesign, freshness tiers, near-duplicate collapse, and claim-strength constraints or abstention. Ask engineering for the cause breakdown from the audit sample; do not fund a generic "improve groundedness" programme.
- Set the launch gate as a per-route contract. Example shape (hypothetical thresholds): evergreen routes ship synthesis at citation precision at or above an agreed bar with unsupported high-severity claims near zero; shopping moves to structured feed-sourced cards because web citations cannot carry price fidelity; high-stakes routes go sources-first with allowlists and abstention; breaking news keeps synthesis only with synchronous verification and as-of timestamps. Gates include freshness p95, cost per answered query per route, and abstention correctness on a no-answer test set. Regression suites need claim-level labels refreshed as the web changes.
- Decide ship/rollback with the trust asymmetry explicit. Users calibrate trust on citation presence, not verification, so decorative citations are worse than no citations: they manufacture confidence. That argues for demoting routes that miss the bar to sources-first UX rather than shipping synthesis with a disclaimer. Price the alternative honestly: sources-first loses convenience and some engagement; unsupported synthesis loses trust, publisher relations, and eventually distribution.
- Publisher fallout is a product workstream, not a PR task. Unsupported claims attributed to real publishers misrepresent them — the exact harm licensing negotiations are about. Actions: attribution accuracy as a tracked metric per publisher, rapid correction/takedown path for misattributed claims, click-through design that sends value back, licensing/revenue-share position, and proactive disclosure to affected partners with the audit method and fix timeline. Bring the sliced data; publishers respond to evidence of a system, not apologies.
- Close the loop in production. Continuous sampled verification with human-audit calibration, per-class dashboards, alerting on precision dips (news events, source changes, model swaps), and a standing rule that model or routing changes re-clear the same gates. Report both sides to leadership: fidelity gained and convenience/cost paid.

$$ \text{citation precision} = \frac{\text{citations entailing their claim}}{\text{all citations}} \qquad \text{gate per query class, never pooled} $$

## Diagram

```text
Audit: 8% of citations do not support their claim
  |
  v
Define: per-claim entailment, severity weighting, denominator
  |
  v
Slice by query class / claim type / source type
  |
  v
Diagnose causes: decorative | truncation | stale | syndication | overreach
  |
  v
Per-route gate: synthesise / structured cards / sources-first / abstain
  |
  +--> publisher plan: attribution metric, correction path,
  |    click-through, licensing position, proactive disclosure
  +--> production loop: sampled verification, dip alerts,
       re-clear gates on model/routing changes
```

## Worked example

Hypothetical worked example (illustrative numbers only): the 8% pooled figure slices into evergreen 2.5%, current-events 9%, shopping/prices 19%, medical-adjacent 12% with severity concentrated in dosage-adjacent claims. Cause analysis: shopping failures are mostly stale pages (price changed, citation points at a page no longer showing it); medical failures are overreach (claim stronger than source); news failures are syndication copies. Decisions: evergreen ships; shopping redesigned to feed-sourced price cards with as-of timestamps; medical-adjacent demoted to sources-first with allowlist and no dosage synthesis; news keeps synthesis with synchronous verification and per-story source caps. Publisher outreach leads with the attribution-accuracy metric and correction SLA. Two routes shipped, one redesigned, one restricted — the pooled number would have forced an all-or-nothing call.

## Alternates

- "Add a disclaimer that citations may be inaccurate": rejected — transfers the verification burden to users who demonstrably do not check, while keeping the trust manufacture.
- "Wait for the next model, it will ground better": rejected — decorative citation is a system property (packing, verification, routing), not only a model property; gates exist precisely for model swaps.
- "Remove citations until fidelity is perfect": viable for a route that cannot clear the bar, but sources-first UX usually dominates it — users keep provenance without false assurance.

## Traps

- Quoting the pooled 8% as the decision metric.
- One groundedness score hiding severity and slice concentration.
- Treating syndicated copies as independent support.
- Funding generic hallucination work without cause diagnosis.
- Forgetting publisher misattribution as a first-order harm.
- Static golden sets decaying as the web changes.

## Follow-ups

- Verification adds 300 ms and 12% cost per query: where do you run it synchronously vs sampled?
- A publisher demands removal after a misattributed claim: your 48-hour plan?
- Precision is 97% but users still distrust answers: what else do you measure?
- How do you evaluate abstention — when not answering is the correct product behaviour?

## Rubric (/100)

- Metric definition: per-claim entailment, severity, denominator (20)
- Slicing by query class/claim type/source type (15)
- Cause diagnosis mapped to distinct fixes (20)
- Per-route launch gate incl. freshness, cost, abstention (20)
- Publisher fallout plan with attribution metric (15)
- Production verification loop and re-gating on changes (10)

## Closing

Citations are a correctness contract, not a UI garnish. Measure entailment per claim, slice ruthlessly, gate per route, and treat publisher attribution as part of the product — that is how an answer engine earns the trust its format claims.

## Sources

- Seed trigger only: Simranjeet Singh, 2026-12-29, https://lnkd.in/p/dXXiGcvG — study list naming Perplexity; opinion, not curriculum. Copy flag: near-identical earlier list by Akshaya Panigrahi, 2026-12-23, https://www.linkedin.com/posts/aiwithakshaya_aiengineering-llm-aiagents-activity-7541491533888540673-AlWr .
- Primary: Perplexity embeddings docs, https://docs.perplexity.ai/docs/embeddings/contextualized-embeddings — public surface; internal architecture unpublished, teardown claims author-inferred (for example Varun Bhatt, https://www.linkedin.com/posts/varunbhtt21_day-34-how-perplexity-built-an-ai-google-activity-7446009372641710080-Duoz ).

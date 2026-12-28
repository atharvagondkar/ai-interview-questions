---
title: Multimodal search quality
group: AI Product Manager
order: 27
---
# Multimodal search quality

> Category: Multimodal / evals · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design quality measurement for multimodal (text+image) search in a shopping app. What breaks, how do you eval it?

## Solution

### Points

- Intent slices: exact product, style inspiration, compatibility ('fits this sofa'), OCR/label reading — each needs its own golden set.
- Metrics: NDCG/human relevance, click→purchase conversion, zero-result rate, reformulation rate; guardrail: sponsored/organic trust.
- Failure modes: image-text mismatch, duplicate listings, unsafe/counterfeit results, bias in skin-tone/size representation.
- Eval loop: production query mining, human raters with visual rubric, model-judge calibrated against humans.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Multimodal search quality”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — relevance across modalities, sliced by intent — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Text + image query
   |
   v
Intent slice: exact product | style | compatibility
              | OCR / label reading
   v
[Multimodal retrieval + ranking]
   |
   v
Metrics per slice: relevance (NDCG / human), click->buy,
  zero-result rate, reformulation rate
   |
   v
Failure mining: mismatch, duplicates, counterfeit,
  representation bias -> golden set refresh
```

## Deep dive — derivations, edge cases and decision rules

Multimodal search quality is hard because a query carries intent that neither modality states alone: a photo of a sofa plus "fits this" is a compatibility constraint, the same photo plus "cheaper" is a price-anchored similarity task, and a photo of a label is an OCR extraction task wearing search clothing. A single relevance score averaged over these intents certifies nothing, since improvements in style inspiration can mask collapse in exact-product matching, which is usually where purchase intent and revenue concentrate. The evaluation design therefore starts from an intent taxonomy mined from production queries, builds a golden set per intent with visual rubrics, and reports ranking quality per slice before any blended number is allowed into a launch review.

For graded relevance, normalised discounted cumulative gain per intent slice is

$$\text{NDCG@}k = \frac{\sum_{i=1}^{k} \frac{2^{rel_i}-1}{\log_2(i+1)}}{\text{IDCG@}k}$$

where $rel_i$ is the human relevance grade at rank $i$. NDCG rewards putting the exact product first far more than filling page one with plausible neighbours, matching shopping behaviour where attention decays sharply. It must be paired with zero-result rate, reformulation rate and click-to-purchase conversion, because a ranker can score well on judged queries while real users rephrase, filter desperately or leave. Model judges can scale grading only after calibration against human raters per intent, with disagreement audits, since a judge sharing the embedding model's visual blind spots will bless its own mistakes.

Hypothetical sensitivity example: traffic mix is $50\%$ exact product, $30\%$ style inspiration, $20\%$ compatibility. A new embedding model changes NDCG@10 by $-0.04$ on exact, $+0.09$ on style and $+0.02$ on compatibility. Blended change is $0.5(-0.04)+0.3(0.09)+0.2(0.02)=-0.020+0.027+0.004=+0.011$, apparently positive. But if exact-product queries convert at $12\%$ versus $3\%$ for style, revenue-weighted impact is proportional to $0.5(0.12)(-0.04)+0.3(0.03)(0.09)+0.2(0.05)(0.02)=-0.0024+0.00081+0.0002=-0.00139$, negative where money is made. Break-even style gain needed to offset the exact loss on a revenue basis is $0.0024/(0.3 \times 0.03)\approx0.267$ NDCG, an implausible jump. Sensitivity: if exact share falls to $25\%$ of traffic, the same model becomes attractive, which is why launch decisions must state the traffic mix they assume and re-check it after seasonal shifts.

Edge cases interviewers probe: counterfeit and unsafe listings that are visually perfect matches require policy filters independent of relevance, because the best match can be the worst result. Representation bias — skin tone, body size, age — in fashion results needs slice audits with human judgement, not only click data that encodes historical exposure. Duplicate listings inflate apparent recall while wasting top ranks, so deduplication quality belongs in the metric suite. Sponsored results blended into organic ranking threaten trust precisely when visual similarity makes ads indistinguishable, requiring labelling tests with real users.

Decision rules: if any high-intent slice regresses beyond its pre-set NDCG floor, then the model does not ship on blended gains; if model-judge agreement with humans falls below the calibrated threshold for an intent, then human grading resumes for that intent; if zero-result or reformulation rates rise while NDCG rises, then suspect golden-set drift and re-mine production queries before celebrating.

Cold-start and catalogue churn complicate every metric above: new listings have no click history, seasonal inventory shifts the query mix, and seller-uploaded images vary wildly in quality. Report quality separately for head queries with rich history and tail queries where the embedding model carries the full burden, because averages dominated by head traffic conceal tail failure. Image-quality gates at upload — resolution, background, duplicate detection — are unglamorous product work that often lifts search quality more than a model upgrade.

### Sources

- CLIP paper: https://arxiv.org/abs/2103.00020
- Flamingo paper: https://arxiv.org/abs/2204.14198

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

relevance across modalities, sliced by intent

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to relevance across modalities, sliced by intent; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Metrics: NDCG/human relevance, click→purchase conversion, zero-result rate, reformulation rate; guardrail: sponsored/organic trust. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Failure modes: image-text mismatch, duplicate listings, unsafe/counterfeit results, bias in skin-tone/size representation. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around relevance across modalities, sliced by intent: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove relevance across modalities, sliced by intent, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Multimodal search quality”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is relevance across modalities, sliced by intent. I would start by intent slices: exact product, style inspiration, compatibility ('fits this sofa'), OCR/label reading — each needs its own golden set. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

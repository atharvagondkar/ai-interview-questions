---
title: 'Your product intuition says ship it, the A/B test says kill it: walk through how you decide, and what you record so the next call is better'
group: Product Manager
order: 320
---
# Your product intuition says ship it, the A/B test says kill it: walk through how you decide, and what you record so the next call is better

> Category: Product sense / experimentation · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: the seed post that triggered this question (Malay Krishna, 2026-12-27, https://lnkd.in/p/drbTicHh) argues product sense is the most important PM skill and can be learned by practising; its favourite practice way is image-only, was not text-verifiable, and is not reconstructed here, its "50+ PMs" figure is an author claim, and its coaching promotion is ignored. Definitions below follow Jules Walter and Shreyas Doshi; practice claims follow Ericsson et al. with Macnamara et al.'s caveat. LinkedIn practice lists are author claims, not norms. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

You championed a feature on product intuition — you believe it serves a real user need and the craft is right. The A/B test reads out negative on the primary metric and the recommendation is kill. Walk through how you decide whether to ship, iterate or kill, when taste may legitimately override a metric, and exactly what you record so that your next intuition-versus-data call is better than this one.

## Angle

Neither "trust the data" nor "trust your gut" is an answer. The disciplined sequence is: compare the readout against the prediction you registered before the test, interrogate experiment validity and metric choice before interrogating your intuition, allow an override only as a falsifiable, guardrailed bet with a named owner and expiry, and journal the whole episode so calibration — not ego or hindsight — grades both your intuition and the test.

## Model solution — key points

- Start from the pre-registered prediction, not from the readout. Product sense, in Doshi's definition, is usually making correct decisions under ambiguity; Walter adds intended user impact. Both imply your intuition should have been stated, before the test, as a falsifiable prediction: which users, what behaviour change, which metric, what magnitude, by when, at what confidence. If that entry exists, the readout is scored against it and the conversation is about which part missed — direction, magnitude, segment or timing. If it does not exist, admit that first: without pre-commitment, "my intuition says ship" is unfalsifiable, hindsight will rewrite what you believed, and any override is ego with a vocabulary. The strongest opening move in this interview is showing the prediction existed before the data did.
- Interrogate the experiment before you interrogate your intuition — but genuinely, not as a search for excuses. Validity checks: was the test powered for the effect size you predicted, or is "negative" actually "inconclusive with a negative point estimate"? Randomisation and instrumentation sanity, sample-ratio mismatch, novelty and primacy effects, interference between variants, and whether the run covered a full usage cycle for this behaviour. Metric checks: is the primary metric the behaviour your prediction actually claimed, or a proxy that can move the wrong way — engagement up because users are confused, time-on-task up because the flow got worse? Segment checks: aggregate negative can hide a strong positive in the target segment diluted by users the feature was never for, and the reverse. Horizon checks: short-term metric cost for long-term retention or trust is a real pattern, but it must be argued with a mechanism and a measurable leading indicator, not asserted as "users will thank us later". Each check either finds a concrete flaw, in which case the remedy is a better test, or it does not, in which case the data stands and the burden shifts to the override case.
- Separate the three decisions the room is conflating. What did we learn (the prediction was wrong in this specific way)? What do we do with this feature (ship, iterate, kill, or ship to a segment)? And what does this say about my judgement (calibration update)? Teams that merge them either kill features to punish intuition or ship them to defend it. A negative readout on the primary metric with intact guardrails and a positive target-segment signal might mean iterate and retest, not kill. A negative readout with guardrail damage — errors, complaints, churn signals, trust metrics — means kill regardless of taste, because taste does not outrank user harm. State the decision rule you pre-registered if you had one; if the rule was "ship if primary metric is non-negative and guardrails hold", honouring it when it hurts is what makes the next test credible.
- Define when taste may legitimately override a metric — narrowly, and always falsifiably. Legitimate grounds: the metric demonstrably misses the intended impact (a quality, trust or accessibility improvement the primary metric cannot see, with a named alternative measure); the effect is real but below detection while cost of shipping is near zero and reversible; a strategic or platform bet whose payoff is option value, judged in a strategy bucket rather than disguised as a metric win; or a segment for whom the feature is essential even though the aggregate is negative. Illegitimate grounds: sunk cost, craft pride, executive preference, "users don't know what they want" as a universal solvent, and long-term claims with no leading indicator. Every override gets the same treatment as any bet: named owner, the specific evidence that would prove it right, guardrails that would force rollback, an expiry or review date, and the displaced work priced. An override without a falsifier is not product sense; it is preference with seniority.
- Record the episode so the next call improves — this is where calibration is built. The journal entry, written at decision time and scored later, contains: the original pre-registered prediction with confidence; the readout and validity checks performed; the decision taken and which rule or override ground justified it; if overriding, the falsifier, guardrails, owner and review date; and the scheduled scoring date. At review, score decision quality separately from outcome quality: overriding on a sound, falsifiable basis that happened to fail is a different lesson from overriding on pride that happened to succeed. Update calibration by bucket — if your high-confidence intuition overrides keep failing, your confidence, not just this feature, is the finding. This is deliberate practice applied to judgement: targeted reps with informative feedback, with Macnamara's caveat kept in view — in low-predictability work, practice transfers weakly, so the journal's value is honest calibration data about yourself, not a promise that intuition becomes infallible.
- Communicate in decision language. Stakeholders do not need a philosophy of taste; they need: here is what I predicted, here is what the test showed, here are the validity checks and what they found, here is the decision and the rule behind it, and if we override, here is what would prove us wrong and when we will check. That framing protects both assets at stake — the feature decision and the credibility of experimentation itself. Teams where PMs override negative readouts on vibes stop running honest tests; teams where a single metric mechanically kills every craft or trust improvement stop building anything the metric cannot see. The PM's job is to keep both failure modes expensive and rare.

$$ \text{override is justified only if} \quad \mathbb{E}[\text{value} \mid \text{evidence}] > \text{cost} + \text{displaced work} \quad \text{with a stated falsifier and review date} $$

## Diagram

```text
Intuition vs readout — decide in this order, record every step
1. Pre-registered prediction?  user / metric / magnitude / date /
   confidence. No entry -> intuition is unfalsifiable; say so.
2. Experiment valid? power, randomisation, instrumentation,
   novelty, cycle coverage. Flaw found -> better test, not ship.
3. Metric right? proxy risk, segment dilution, horizon.
   Guardrail damage (errors, trust, churn) -> kill, taste loses.
4. Override? only on named grounds (metric blind spot, near-zero
   reversible cost, strategic option, essential segment)
   + falsifier + guardrails + owner + expiry + displaced work.
5. Journal it: prediction, readout, checks, decision, review date.
   Score decision quality separately from outcome; update calibration.
```

## Worked example

Hypothetical worked example (illustrative numbers only): a PM predicts an AI-generated meeting summary will raise weekly sharing of meeting notes among team leads from 18% to at least 26% within four weeks, confidence 70%, guardrails on edit-before-share rate and complaint rate. The A/B test reads primary metric down 1.2 percentage points, not significant at the powered effect size; guardrails flat. Validity checks: power was adequate for a 5-point effect, not for 2; no sample-ratio mismatch; run covered three full weekly cycles. Segment check: team leads with five or more meetings a week — the predicted segment — share up 6 points, while occasional users share less, apparently put off by summary quality on short meetings. Metric check: unedited-share rate fell, but share-after-light-edit rose, suggesting the quality bar, not the concept, is the issue for part of the population. Decision: do not ship to everyone on intuition, do not kill on the aggregate; iterate on short-meeting summary quality, ship to the high-meeting segment where the prediction held, and retest with the segment as primary population and a pre-registered rule. Journal entry records the original prediction (direction right in target segment, magnitude and population wrong), the checks, the decision, and a six-week scoring date. If the retest fails in-segment, the feature is killed and her 70% bucket takes the calibration hit it earned. Numbers invented; the transferable moves are prediction-first, validity before ego, segment and metric interrogation, override only as a falsifiable bet, and a journal entry that makes the next call measurably better.

## Alternates

- **Kill on the readout, always** — Wins for experimentation credibility and speed; loses when the metric is blind to quality, trust or accessibility, when the aggregate hides the target segment, or when "negative" is really underpowered — mechanical killing teaches teams to only build what the primary metric can see.
- **Ship on intuition, always** — Wins occasionally on craft-led breakthroughs; loses systematically, because unfalsifiable taste cannot be calibrated, sunk cost and pride masquerade as sense, and honest testing dies in the organisation.
- **Iterate forever** — Wins as conflict avoidance; loses on opportunity cost — every retest displaces other work, so iteration needs the same falsifier, budget and expiry as an override.

## Traps

- No pre-registered prediction, so intuition retrofits itself to whatever the readout says.
- Validity-checking as excuse-hunting: running checks until one can be spun, rather than accepting a clean negative result.
- Overriding on sunk cost, craft pride or seniority, with no falsifier, guardrails or expiry.
- Ignoring guardrail damage because the primary-metric argument feels winnable; taste never outranks user harm.
- Segment-mining after the fact until some slice is positive, without pre-specifying the segment or retesting.
- Long-term-value claims with no mechanism or leading indicator.
- Scoring the episode by outcome alone, so a lucky override teaches overconfidence and a sound one teaches timidity.
- Winning the argument and losing the system: overrides so frequent that teams stop believing tests matter.

## Follow-ups

**1. The test is clean, powered, negative, guardrails flat, no segment story. Your intuition still says ship. What do you do?** Kill or shelve it, and journal the miss at full confidence cost. A clean negative on the behaviour you predicted is exactly the feedback that calibrates intuition; overriding it teaches yourself that predictions are decorative. If a strategic ground genuinely exists, move it to a strategy bucket with option-value reasoning and an expiry — do not relabel it a product-sense win.

**2. How do you distinguish taste from preference in yourself?** Taste makes predictions: which users, what behaviour, what quality bar, what would prove it wrong. Preference makes adjectives. If I cannot state the falsifier, I treat it as preference and it gets no override rights.

**3. The primary metric is negative but a trust or quality measure the test was not powered on looks positive. Ship?** Not on that alone — that is a hypothesis for a retest with the trust measure pre-registered as primary or co-primary, unless shipping cost is near zero, reversible, and guardrails are monitored with a rollback trigger. Post-hoc metric shopping is how negative tests become launches.

**4. An executive orders the ship despite the readout. Your move?** Price it as an override in the open: honest readout attached, named owner, displaced work, guardrails, falsifier and review date in the journal. Do not falsify the readout or your prediction to make the decision look data-led; the record protects the team and the next decision.

**5. How many journal entries before you trust your own calibration?** Dozens of matured entries for rough bucket-level claims; before that, report miss patterns qualitatively. Calibration is a long-run property — which is precisely why recording starts now, including this episode.

**6. When is intuition legitimately stronger than a test?** When the test cannot measure the intended impact — rare-event safety, accessibility, long-horizon trust, or a segment too small to power — and even then intuition must name the alternative evidence, guardrails and review that substitute for the readout. Unmeasurable-by-this-test is not unmeasurable.

## Rubric (/100)

| Dimension | Points | What earns them |
|---|---:|---|
| Prediction-first framing | 20 | Pre-registered falsifiable prediction with confidence; admits absence if none |
| Experiment interrogation | 25 | Power, validity, metric/proxy, segment and horizon checks, honestly applied |
| Decision discipline | 20 | Separates learning, feature decision and judgement update; honours pre-set rule; guardrails veto |
| Override conditions | 20 | Narrow legitimate grounds; falsifier, owner, expiry, displaced work; pride/sunk cost rejected |
| Recording and calibration | 15 | Journal contents specified; decision vs outcome quality; calibration update by bucket |

## Closing

I would start from the prediction I registered before the test, because intuition that was never stated falsifiably cannot be scored and should not override anything. Then I would interrogate the experiment honestly — power, validity, metric choice, segment dilution, horizon — accepting a clean negative result if that is what the checks find, and treating guardrail damage as an automatic kill. Taste may override a metric only on narrow, named grounds — a demonstrable metric blind spot, near-zero reversible cost, a strategic option, an essential segment — and only as a falsifiable bet with guardrails, an owner, an expiry and the displaced work priced. Finally I would journal the whole episode and score decision quality separately from outcome, updating my calibration by confidence bucket. That record is what turns one painful readout into better judgement: the next time my intuition and a test disagree, I will know, from evidence, how much my intuition at that confidence level has actually been worth.

## Sources

- Malay Krishna, 2026-12-27, https://lnkd.in/p/drbTicHh — seed trigger only: product sense as the most important, learnable-by-practice PM skill; favourite practice way image-only, not reconstructed; "50+ PMs" author claim; coaching promotion ignored.
- Primary: Jules Walter, "Product sense", Lenny's Newsletter, https://www.lennysnewsletter.com/p/product-sense — consistently crafting products/changes with intended user impact; empathy plus creativity.
- Primary (course page, promotion flagged): Shreyas Doshi, Maven, https://maven.com/shreyas-doshi/product-sense — usually correct product decisions under major ambiguity, improvable by practice; student counts are author claims.
- Primary: Ericsson, Krampe & Tesch-Römer (1993), *Psychological Review* 100(3), 363–406, DOI 10.1037/0033-295X.100.3.363 — deliberate practice conditions; no 10,000-hour threshold in the paper.
- Primary (evidence caveat): Macnamara, Hambrick & Oswald (2014), *Psychological Science* 25(8), 1608–1618 (2018 corrigendum) — practice explains far less variance in professions; association, not proven causation.
- Creator evidence, author claims unverified: Seyi Jesuloluwa on tracked small bets and arguing both sides, https://www.linkedin.com/posts/seyijesuloluwa_product-sense-is-not-a-gift-it-is-a-skill-activity-7475427537347768320-q_9x ; Nidhi Mishra on should-build / should-kill / when-to-stop as taste, https://www.linkedin.com/posts/nidhi-mishra-760143311_ai-productmanagement-activity-7454371302783512576-AEXk .

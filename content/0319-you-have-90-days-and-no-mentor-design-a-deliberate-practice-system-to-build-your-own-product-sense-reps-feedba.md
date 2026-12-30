---
title: 'You have 90 days and no mentor: design a deliberate-practice system to build your own product sense — reps, feedback sources and how you would know it is working'
group: Product Manager
order: 319
---
# You have 90 days and no mentor: design a deliberate-practice system to build your own product sense — reps, feedback sources and how you would know it is working

> Category: Product sense / execution · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: the seed post that triggered this question (Malay Krishna, 2026-12-27, https://lnkd.in/p/drbTicHh) argues product sense is the most important PM skill and can be learned by practising; its favourite practice way is image-only, was not text-verifiable, and is not reconstructed here, its "50+ PMs" figure is an author claim, and its coaching promotion is ignored. The system below is built from primary sources (Ericsson et al. on deliberate practice, Macnamara et al. as the evidence caveat, Jules Walter and Shreyas Doshi for the definition), not from that image or from LinkedIn practice lists, whose claims are author claims. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

You are a PM who suspects your product sense is your weakest dimension. You have 90 days, a full day job, and no mentor. Design a deliberate-practice system to build your own product sense: what reps you would run, where feedback comes from without a mentor, what cadence survives delivery pressure, and — most importantly — how you would know, with evidence, whether it is working.

## Angle

Product sense — usually making correct product decisions under ambiguity, with intended user impact — is trainable only if practice is deliberate: targeted at a diagnosed weakness, effortful, and closed by informative feedback. Without a mentor, the feedback has to be manufactured from pre-committed predictions scored against user behaviour, shipped outcomes and peer forecasts; "I read teardowns for 90 days" is consumption, not a system, and hours are the wrong metric in a low-predictability profession.

## Model solution — key points

- Start by defining the target and diagnosing the weakness, because "improve product sense" is not trainable as stated. Decompose sense into empathy (stating a specific user's job, constraints and workaround), domain knowledge (which moves are even available), creativity (genuinely different solution shapes), and taste or quality bar (what is good, what is slop, what must never ship). Then audit evidence: re-read your last ten product calls, roadmap bets and critique positions, and classify the misses. If you never wrote predictions down, say so — that absence is the first finding and the first fix. The 90 days aim at the component where misses cluster, not at generic improvement, and not at the component you enjoy. An interviewer is listening for whether you train a weakness or perform a hobby.
- State the practice theory honestly, including its limits. Ericsson, Krampe and Tesch-Römer's deliberate practice is effortful, designed activity targeting specific weaknesses with immediate informative feedback and repetition at the edge of ability — not work, not play, not accumulated experience, and not a 10,000-hour threshold, which is a popularisation rather than a finding. Then the caveat that separates strong answers: Macnamara, Hambrick and Oswald's meta-analysis found deliberate practice explained roughly 14% of performance variance overall and far less in professions, association rather than proven causation. In a low-predictability domain with slow, noisy feedback, you therefore optimise feedback quality and calibration, not hour-counting, and you treat your own system as a hypothesis the 90 days will test. Promising that a routine guarantees sense is a red flag; designing a loop that could prove itself wrong is the signal.
- Manufacture feedback without a mentor, ranked by validity. Highest: shipped-outcome feedback — your own features' adoption, retention, task success and guardrails against predictions registered before launch — and observed user behaviour: watching real users attempt real tasks, plus support-ticket, churn and win/loss evidence. Next: scored peer critique, where two or three peers each commit to a written prediction before outcomes are known, so disagreement becomes measurable instead of theatrical; peers are forecasters to be scored, not oracles. Next: structured self-review of artefacts — decision memos, journal entries, critique notes — looking for recurring miss patterns. Lowest, and explicitly deprioritised: passive consumption, social approval, and framework fluency. Applause in a review room rewards sounding right, which is close to orthogonal to being right for users. Name the latency problem too: shipped outcomes are high-validity but slow, so the system pairs them with faster, slightly weaker signals — prototype task tests, concierge runs, small-bet experiments — to get more scored reps per month.
- Make the prediction journal the spine. Before any teardown conclusion, launch, experiment readout or roadmap bet is known, write an immutable entry: decision or claim, user and behaviour predicted, metric and magnitude, date by which it should be visible, confidence as a percentage, and what evidence would prove you wrong. Vague entries ("users will love it") cannot miss and therefore cannot teach. Review matured entries on a fixed cadence and score direction, magnitude, segment and timing misses separately, because each implies a different next rep. Score decision quality separately from outcome quality — a sound 70% bet that failed is not a mistake to unlearn, and a lucky sloppy call is not a skill to repeat — which is the guard against outcome bias and hindsight bias rewriting what you believed. Include failed and mediocre products in teardown reps to counter survivorship bias; deconstructing only winners teaches admiration, not judgement. Jules Walter's practices — observe people, deconstruct products, learn from great thinkers, stay curious — become inputs to this loop; pre-commitment and scoring are what convert them from consumption into training.
- Lay out the 90 days in phases with a cadence that survives a day job. Days 1–14, baseline: audit past calls, start the journal on every significant decision, run two observed-user sessions, and record starting calibration honestly even if the sample is small. Days 15–60, targeted reps: weekly cycle of one observed-user or support-evidence review, one scored teardown or peer-prediction exchange aimed at the diagnosed weakness, one journal review of matured fast entries, plus a prediction attached to every real product decision as it happens. Days 61–90, harder reps and review: raise difficulty — predictions on segments you know least, quality-bar calls on AI outputs where over-trust is the risk, kill/stop recommendations with stated falsifiers — and do a full calibration review against baseline. Total load is a few hours a week attached to existing work. State the degradation rule: when delivery pressure spikes, shrink the rep, never drop the pre-commitment; a two-line scored prediction beats an abandoned elaborate ritual.
- Define "working" before starting, with numbers that could disappoint you. Primary evidence: calibration — hit rate within confidence buckets moving toward stated confidence, and a falling Brier score across dozens of matured entries, not three anecdotes. Secondary: miss-pattern shift (the diagnosed weakness producing fewer or smaller misses), prediction coverage (share of significant decisions with a journal entry), and decision-quality scores from peer review. Explicitly reject vanity evidence: hours logged, teardowns read, followers, praise, course completion. Also state the stop/adjust rule: if after 60 days calibration is flat and the same miss pattern recurs, the reps are wrong or the feedback is too weak — change the rep type or feedback source rather than adding hours. That willingness to falsify your own system is, itself, product sense applied to yourself.

$$ \text{Brier score} = \frac{1}{N}\sum_{i=1}^{N} (p_i - o_i)^2 \qquad \text{calibration gap} = \left|\, \text{mean stated confidence} - \text{observed hit rate} \,\right| \text{ per bucket} $$

## Diagram

```text
90 days, no mentor — feedback is manufactured, not awaited
Days 1-14   baseline: audit last 10 calls, start journal,
            2 observed-user sessions, record starting calibration
Days 15-60  weekly targeted reps at the diagnosed weakness:
            observe users / scored teardown / peer predictions
            + a pre-committed prediction on every real decision
Days 61-90  harder reps: unknown segments, quality-bar and
            kill/stop calls with falsifiers; full review
Spine:      predict (user, metric, magnitude, date, confidence)
            -> score hit/miss + calibration -> aim next rep at miss
Working = calibration improves; not hours, applause or teardowns read
```

## Worked example

Hypothetical worked example (illustrative numbers only): a PM audits ten past calls and finds seven misses are magnitude overestimates sourced from power-user conversations — empathy for the mainstream segment is the weakness. Baseline journal entries over the first two weeks: her 70–80% confidence predictions hit 40% of the time. The weekly rep is therefore specific: one observed session with a mainstream (non-power) user, one prediction about mainstream behaviour written before checking analytics, and a peer exchange where a colleague forecasts the same launch. By day 60 she has 31 matured entries; the 70–80% bucket now hits 62%, Brier score down from a hypothetical 0.26 to 0.20, and magnitude misses have shrunk because she discounts power-user-sourced estimates explicitly in entries. Days 61–90 she adds quality-bar reps on AI-generated summaries, predicting unedited-share rates and dominant failure class. At day 90 she can claim, with evidence, narrower and better-calibrated judgement on mainstream segments — not "killer product sense", and she says exactly that. Numbers invented; the transferable structure is diagnosis, manufactured feedback, pre-commitment, calibration as the success metric, and a claim sized to the evidence.

## Alternates

- **Mentor-substitute via courses and content** — Wins for vocabulary and frameworks quickly; loses as a sense-building system because consumption provides no scored feedback, and completion certificates measure attendance, not judgement. Useful as input to reps, not as the rep.
- **Daily teardown habit, no journal** — Wins on consistency and pattern exposure; loses because without pre-committed predictions nothing can be wrong, survivorship bias goes uncorrected, and 90 teardowns later calibration is unmeasured and probably unchanged.
- **Only shipped-outcome feedback** — Wins on validity; loses on rep count and latency — a quarter may yield three matured outcomes, too few to calibrate or to aim weekly reps. Pair with faster weaker signals instead.

## Traps

- Counting hours or content consumed as practice; deliberate practice is targeted, effortful and feedback-closed, and transfers weakly in professions anyway.
- Training the enjoyable strength instead of the diagnosed weakness.
- Vague, unfalsifiable predictions that cannot miss, or journal entries edited after outcomes.
- Using applause, likes or critique-room praise as the feedback signal.
- Deconstructing only winning products and attributing outcomes to decisions when distribution, timing or luck did the work.
- Grading decisions purely by outcomes, learning superstitions from lucky calls.
- A cadence that requires heroic weekend sessions and collapses under delivery pressure, with no degradation rule.
- Declaring success at day 90 from anecdotes instead of pre-defined calibration evidence.

## Follow-ups

**1. You have no peers willing to exchange predictions either. What then?** Manufacture disagreement with yourself across time: write the strongest counter-prediction and what evidence would favour it, score both, and use public artefacts with known-later outcomes — predict a launched feature's reception before reading results, or forecast metrics for products whose numbers will be reported. Observed-user sessions and shipped outcomes remain available without anyone's permission.

**2. How many predictions do you need before calibration means anything?** Dozens of matured entries for even rough bucket estimates; with ten entries, report direction and miss patterns, not precise calibration claims. That is why fast, small reps matter alongside slow shipped outcomes — rep count is a design constraint, not an afterthought.

**3. Your calibration improves but your product outcomes do not. Is the system working?** Partially: better-calibrated judgement is real progress and usually precedes outcome improvement, but check whether predictions are too safe — forecasting only easy, low-stakes things inflates calibration without building sense. Raise rep difficulty and stakes; sense is judgement under ambiguity, not accuracy on trivia.

**4. Where does taste fit — is it trainable or innate?** Treat taste as a quality bar that can be made explicit and tested: predict which outputs users will trust, where they will over-trust, and which failure class dominates, then score it. Some component may be dispositional, and the evidence caveat applies, but "unmeasurable" is usually an excuse to skip the journal.

**5. How is this different from preparing for product-sense interviews?** Interview prep trains case structure and communication under time pressure, with mock scoring; this system trains on-the-job judgement against real user evidence over weeks. The journal helps both, but conflating them produces PMs who sound structured and still mispredict their own users.

**6. What would make you abandon the system?** Pre-commit to it: if after 60 days, with adequate rep count, calibration is flat and the same miss pattern recurs despite changing rep type once, the feedback sources are too weak or the diagnosis was wrong — re-diagnose from the journal rather than adding hours. Abandoning a falsified system is the system working at the meta level.

## Rubric (/100)

| Dimension | Points | What earns them |
|---|---:|---|
| Diagnosis | 20 | Decomposes sense, audits past calls, targets the component where misses cluster |
| Practice theory | 15 | Deliberate-practice conditions correct; Macnamara caveat; no hour-counting or guarantees |
| Feedback without mentor | 25 | Sources ranked by validity and latency; peer predictions scored; applause rejected |
| Journal protocol | 20 | Falsifiable pre-commitment, immutable entries, decision vs outcome quality, bias guards |
| 90-day cadence | 10 | Phased plan attached to day job, degradation rule, harder reps over time |
| Evidence of working | 10 | Calibration/Brier pre-defined, vanity metrics rejected, stop/adjust rule stated |

## Closing

I would not spend 90 days consuming product content and call it practice. I would decompose product sense, audit my last ten calls to find where my misses cluster, and aim every rep at that weakness. With no mentor, feedback has to be manufactured: a prediction journal with falsifiable, pre-committed entries scored against shipped outcomes, observed user behaviour and peer forecasts, ranked by validity and paired fast signals with slow ones so the rep count is high enough to calibrate. The cadence is a few hours a week attached to real decisions, with a degradation rule that shrinks reps under pressure but never drops pre-commitment. And I would define success in advance as calibration — confidence buckets matching hit rates, Brier score falling across dozens of entries — while stating the evidence caveat plainly: in a low-predictability profession, practice transfers weakly, so the system optimises feedback quality and must be willing to falsify itself. That is a claim sized to evidence, which is what product sense looks like when applied to yourself.

## Sources

- Malay Krishna, 2026-12-27, https://lnkd.in/p/drbTicHh — seed trigger only: product sense as the most important, learnable-by-practice PM skill; favourite practice way image-only, not reconstructed; "50+ PMs" author claim; coaching promotion ignored.
- Primary: Ericsson, Krampe & Tesch-Römer (1993), "The role of deliberate practice in the acquisition of expert performance", *Psychological Review* 100(3), 363–406, DOI 10.1037/0033-295X.100.3.363 — effortful, designed, weakness-targeted practice with immediate informative feedback; no 10,000-hour threshold in the paper.
- Primary (evidence caveat): Macnamara, Hambrick & Oswald (2014), *Psychological Science* 25(8), 1608–1618 (2018 corrigendum) — deliberate practice explained roughly 14% of variance overall, far less in professions; association, not proven causation.
- Primary: Jules Walter, "Product sense", Lenny's Newsletter, https://www.lennysnewsletter.com/p/product-sense — intended user impact via empathy and creativity; observe people, deconstruct products, learn from great thinkers, curiosity.
- Primary (course page, promotion flagged): Shreyas Doshi, Maven, https://maven.com/shreyas-doshi/product-sense — usually correct decisions under major ambiguity, improvable by practice; student counts are author claims.
- Creator evidence, author claims unverified: Seyi Jesuloluwa on tracked small bets, https://www.linkedin.com/posts/seyijesuloluwa_product-sense-is-not-a-gift-it-is-a-skill-activity-7475427537347768320-q_9x ; Ankit Shukla on weekly peer product exercises (newsletter promotion flagged), https://www.linkedin.com/posts/ankythshukla_a-cricketer-does-1000-hours-of-net-practice-activity-7504047306401349632-EdJw .

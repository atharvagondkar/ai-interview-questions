---
title: Reward hacking in post-training
group: AI Engineering
order: 48
---
# Reward hacking in post-training

> Category: Post-training / safety · Difficulty: hard · Company: Google · Status: single report · Sourcename: DEV / LLM Dojo — what OpenAI, Anthropic, Mistral and Meta ask

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your RLHF/RLVR model is reward hacking. How do you detect it and what do you change?

## Solution

### Points

- Signals: reward up while human eval flat/down, length/format exploits, sycophancy, refusal gaming, test-set contamination patterns.
- Detection: held-out human-graded evals, adversarial prompt suites, KL divergence from base, qualitative transcript review.
- Fixes: better reward model data (hard negatives), KL penalty tuning, reward shaping/caps, process supervision, ensemble judges.
- Process: red-team before each training run; publish internal eval deltas, not just reward curves.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is proxy reward vs true objective divergence.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Policy training -> reward curve rising
                        |
                        v
Held-out human eval flat/down?  <-- hacking signal
Length/format exploits, sycophancy, refusal gaming
                        |
                        v
Detect: adversarial suites, KL from base,
        transcript review, contamination checks
                        |
                        v
Fix: hard negatives, KL tuning, reward caps,
     process supervision, ensemble judges
Red-team before each run; report eval deltas
```

## Deep dive — derivations, edge cases and decision rules

Reward hacking is optimisation against a proxy: the reward model $\hat{R}$ equals the true objective $R$ plus error, $\hat{R}=R+\varepsilon$, and gradient ascent on $\hat{R}$ preferentially finds inputs where $\varepsilon$ is large and positive. The policy is not being deceptive; it is doing exactly what the objective says, which is why the fix is never "tell it not to". The KL penalty to a reference policy is the main brake: maximising $\mathbb{E}[\hat{R}]-\beta\,\mathrm{KL}(\pi\|\pi_{ref})$ has a closed-form optimum $\pi^*\propto\pi_{ref}\exp(\hat{R}/\beta)$, showing $\beta$ directly sets how far the policy may chase reward — small $\beta$ permits large excursions into regions where the reward model's error is untested. Empirically, proxy reward keeps rising with KL while true reward follows an inverted-U, peaking then declining; the practical quantity is therefore reward gained per nat of KL, and a run whose proxy climbs while held-out human judgement stalls has crossed the peak. Detection relies on measurements the optimiser cannot see: held-out human-graded sets, adversarial suites targeting known exploits (length, formatting, sycophancy, refusal gaming), and qualitative transcript reading, because aggregate metrics hide the specific behaviour being amplified. Length deserves special suspicion: if reward correlates with length in preference data, the policy discovers verbosity, and length-controlled win rates are the honest comparison. In RLVR the verifier is exact but narrow — tests can be gamed by hardcoding, exploiting the harness, or producing degenerate solutions that pass checks without solving the task — so verifier design is reward design.

$$
\max_\pi\ \mathbb{E}_{y\sim\pi}[\hat{R}(y)]-\beta\,\mathrm{KL}(\pi\|\pi_{ref}) \;\Rightarrow\; \pi^*(y)\propto\pi_{ref}(y)\,e^{\hat{R}(y)/\beta}
$$

**Hypothetical sensitivity example.** Suppose, hypothetically, checkpoints at KL $0, 2, 5, 10, 20$ nats show proxy reward $0, 1.0, 1.6, 2.1, 2.5$ while held-out human win rate versus the base model runs $50\%, 56\%, 59\%, 57\%, 51\%$. True quality peaks near KL $5$; training to KL $20$ buys $0.9$ more proxy units and loses 8 points of human preference — the run after the peak is pure hacking. Sensitivity to $\beta$: doubling $\beta$ roughly halves the KL reached at the same step count in this picture, landing near the peak but also slowing genuine improvement early, so the efficient procedure is checkpoint selection on held-out human or trusted-judge evals rather than a single $\beta$ guess. Sample-size sensitivity: distinguishing 59% from 57% win rate needs on the order of $(2\sqrt{0.25}/0.02)^2\approx2{,}500$ paired comparisons, so small eval sets will happily select a hacked checkpoint by noise — budget eval size to the differences you claim to detect.

Probes: "Just train a better reward model" — necessary but insufficient; any fixed proxy has exploitable error, so combine fresher preference data on current-policy outputs (hard negatives where the proxy is fooled) with KL discipline and checkpoint selection. "Ensemble of judges?" — helps if errors are decorrelated; judges sharing training data share blind spots, so measure disagreement and audit where they agree suspiciously. "Process supervision instead of outcome reward?" — denser signal, harder to game per step, but step labels are costly and can themselves be gamed into plausible-looking reasoning. "The hack is harmless formatting" — decide explicitly; some exploits are acceptable style, others mask capability loss, and the eval suite must encode that judgement.

Decision rules: if proxy reward rises while held-out human eval is flat or falling across two checkpoints, then stop and select the earlier checkpoint. If length grows materially during training, then report length-controlled metrics before claiming improvement. If KL per step accelerates, then raise $\beta$ or cut learning rate before the policy leaves the reward model's competence region. If a new exploit class is found, then add it to the adversarial suite and to reward-model training data before the next run. If eval sets are too small to detect the differences being selected on, then enlarge them or stop selecting on noise.

### Sources

- [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760)
- [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155)

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

proxy reward vs true objective divergence

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to proxy reward vs true objective divergence; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Detection: held-out human-graded evals, adversarial prompt suites, KL divergence from base, qualitative transcript review. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Fixes: better reward model data (hard negatives), KL penalty tuning, reward shaping/caps, process supervision, ensemble judges. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around proxy reward vs true objective divergence: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on proxy reward vs true objective divergence.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Reward hacking in post-training”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is proxy reward vs true objective divergence. I would start by signals: reward up while human eval flat/down, length/format exploits, sycophancy, refusal gaming, test-set contamination patterns. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

---
title: Top-k / top-p decoding in NumPy
group: AI Engineering
order: 41
---
# Top-k / top-p decoding in NumPy

> Category: Coding / sampling · Difficulty: medium · Company: Mistral AI · Status: single report · Sourcename: DEV / LLM Dojo — what OpenAI, Anthropic, Mistral and Meta ask

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Given logits from a toy LM, implement greedy, top-k and top-p (nucleus) decoding in NumPy. Edge cases?

## Solution

### Points

- Greedy = argmax; temperature divides logits before softmax; top-k keeps k highest, renormalise.
- Top-p: sort descending, cumulative probability, keep smallest set with cum ≥ p (include the crossing token), renormalise, sample.
- Edge cases: p=1 keeps all, ties, -inf logits, numerical stability via max subtraction, RNG seeding for tests.
- Tests: distribution sums to 1, greedy equals top-k k=1, top-p with tiny p ≈ greedy.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is correct nucleus truncation and renormalisation.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Logits -> divide by temperature -> softmax (max-subtracted)
   |              |                       |
   v              v                       v
Greedy:       Top-k: keep k          Top-p: sort desc,
argmax        highest,               cumulative prob,
              renormalise            keep smallest set
                                     cum >= p, renormalise
                        |
                        v
                     Sample (seeded RNG in tests)
Tests: sums to 1; greedy = top-k k=1; tiny p ~ greedy
```

## Deep dive — derivations, edge cases and decision rules

All three decoders are operations on one distribution. Temperature rescales logits before softmax, $p_i(T)\propto e^{z_i/T}$; the odds between two tokens become $(p_i/p_j)^{1/T}$, so halving $T$ squares every odds ratio — a token at 0.6 versus 0.3 (odds 2) becomes odds 4, roughly 0.8 versus 0.2 after renormalisation over just those two. As $T\to0$ this tends to greedy argmax; as $T\to\infty$ it tends to uniform over the vocabulary, including garbage, which is why temperature alone is a blunt instrument. Top-$k$ truncates by rank: keep the $k$ largest probabilities and renormalise, $p'_i=p_i/\sum_{j\in S}p_j$ for $i\in S$. Its flaw is rank-blindness to shape — when the model is certain (top token 0.99), top-50 still admits 49 tokens sharing 1% that renormalisation inflates; when the model is genuinely uncertain across 200 tokens, top-50 amputates real options. Top-$p$ truncates by mass instead: sort descending, keep the smallest set whose cumulative probability reaches $p$, always including the token that crosses the threshold. The nucleus size adapts to entropy — one token when confident, many when not — which is the entire argument for nucleus sampling, and the implementation detail candidates fumble is the shift: keep token $i$ if cumulative probability before it is below $p$, equivalently remove tokens where $\text{cumsum}-p_i\ge p$. Getting this off by one either drops the crossing token (nucleus mass below $p$) or admits an extra tail token every step.

$$
p'_i=\frac{p_i}{\sum_{j\in S}p_j}\ \text{for } i\in S, \qquad S=\text{smallest set with } \sum_{j\in S}p_j\ge p
$$

**Hypothetical sensitivity example.** Suppose, hypothetically, sorted probabilities $[0.50,0.25,0.12,0.06,0.04,0.03]$ and $p=0.9$. Cumulative sums run $0.50,0.75,0.87,0.93$, so the nucleus is the first four tokens, mass $0.93$, renormalised to $[0.538,0.269,0.129,0.065]$. Dropping $p$ to $0.85$ shrinks the nucleus to three tokens (cumulative $0.87$) and the top token rises to $0.50/0.87\approx0.575$. Now apply temperature $T=0.7$ first: odds sharpen, probabilities become roughly proportional to $p_i^{1/0.7}$, giving approximately $[0.61,0.23,0.09,0.04,\ldots]$, and the $p=0.9$ nucleus shrinks to three tokens — temperature and top-$p$ interact multiplicatively, so tuning both at once confounds experiments. The crossover to name: when top-1 probability already exceeds $p$, nucleus sampling is exactly greedy regardless of temperature above zero, so for factual extraction tasks the honest setting is greedy, not a low temperature pretending to be deterministic.

Edge cases: $p=1$ must keep everything (floating-point cumulative sums may end at $0.9999999$, so compare with tolerance); $p$ tiny or $k=1$ must equal greedy; ties at the $k$-th position need a deterministic tie-break, usually lower token id, or tests flake across sort implementations; $-\infty$ logits (masked tokens) must stay excluded after temperature division, and all-$-\infty$ input should raise rather than return NaNs from softmax. Numerically, subtract the max logit before exponentiating. Sampling itself: draw $u\sim\mathrm{Uniform}(0,1)$ and walk the cumulative distribution, or use the Gumbel-max trick, $\arg\max_i(\log p'_i+g_i)$ with $g_i$ Gumbel noise — elegant, and a good probe answer for how batched sampling avoids explicit CDF search. Seeding: pass an explicit RNG so unit tests assert exact sequences, and test distribution properties (sums to one, support size) separately from sampled outcomes.

Decision rules: if the task has one correct answer, then use greedy and say why sampling only adds variance. If nucleus size is routinely one, then your $p$ or temperature is doing nothing — retune or admit it is greedy. If you combine temperature with top-$p$, then fix one and sweep the other. If tests are flaky, then seed the RNG and assert on distributions, not draws. If logits contain $-\infty$ or NaN, then validate before softmax, because silent NaNs sample token zero forever.

Implementation-wise, prefer argpartition over a full sort for top-$k$ when the vocabulary is large, since selecting $k$ of 128k logits is cheaper than sorting all of them every token; top-$p$ genuinely needs sorted order, but only until cumulative mass crosses $p$, which partial selection plus a small sort can exploit.

### Sources

- [The Curious Case of Neural Text Degeneration](https://arxiv.org/abs/1904.09751)
- [Hugging Face Transformers generation documentation](https://huggingface.co/docs/transformers/v4.26.1/en/main_classes/text_generation)

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

correct nucleus truncation and renormalisation

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to correct nucleus truncation and renormalisation; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Top-p: sort descending, cumulative probability, keep smallest set with cum ≥ p (include the crossing token), renormalise, sample. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Edge cases: p=1 keeps all, ties, -inf logits, numerical stability via max subtraction, RNG seeding for tests. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around correct nucleus truncation and renormalisation: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on correct nucleus truncation and renormalisation.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Top-k / top-p decoding in NumPy”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is correct nucleus truncation and renormalisation. I would start by greedy = argmax; temperature divides logits before softmax; top-k keeps k highest, renormalise. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

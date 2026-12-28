---
title: Voice agent latency pipeline
group: AI Engineering
order: 58
---
# Voice agent latency pipeline

> Category: Voice / realtime · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design a real-time voice agent: ASR → LLM → TTS with barge-in. Latency budget and failure handling.

## Solution

### Points

- Budget: endpointing ~200ms, ASR partials streaming, LLM first token, TTS first audio — target <800ms response gap.
- Streaming pipeline with partial hypotheses; speculative LLM start on partial transcript where safe.
- Barge-in: user speech cancels TTS + generation immediately; state machine for turn-taking.
- Fallbacks: ASR low confidence → clarify; LLM timeout → filler + retry; human handoff with transcript.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is streaming everything, budget per stage.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
User speech -> streaming ASR (partials)
                    |
        endpointing ~200ms; speculative LLM start
        on partial transcript where safe
                    v
              LLM first token -> streaming TTS
                    |
                    v
              First audio; gap target <800ms
Barge-in: user speech cancels TTS + generation at once
Fallbacks: low ASR confidence -> clarify;
  LLM timeout -> filler + retry; human handoff
```

## Deep dive — derivations, edge cases and decision rules

Conversational turn gaps in human speech run ~200 ms; users tolerate somewhat more from a machine, but perceived responsiveness degrades sharply past ~800 ms–1 s, so the budget is a sum of stage latencies that must be engineered, not hoped for: $$T_{\text{gap}} = T_{\text{endpoint}} + T_{\text{ASR final}} + T_{\text{LLM TTFT}} + T_{\text{TTS first audio}} + T_{\text{network/jitter}}$$ Endpointing is the hidden tax: voice-activity detection must wait for silence to declare end-of-turn, and shortening the hangover from 700 ms to 250 ms saves 450 ms but raises false cutoffs when users pause mid-thought — a precision/latency trade tuned per use case (command-and-control tolerates aggressive endpointing; dictation and elderly users do not). Streaming collapses the sum: ASR emits partial hypotheses while the user speaks, so at endpoint only the finalisation delta remains; the LLM can start on a stable partial prefix speculatively; TTS synthesises sentence-by-sentence, so first audio needs only the first clause, not the full reply. Speculative LLM start is a bet: if the partial transcript changes materially with probability $q$, expected saving is $(1-q) \times T_{\text{saved}} - q \times T_{\text{restart}}$, positive only when partials are stable — measure prefix stability of your ASR before enabling. Barge-in is a state-machine problem: user speech during TTS playback must cancel synthesis and generation within ~100–200 ms, flush buffered audio, and record exactly what the user heard (played prefix, not generated text) into conversation state, or the agent will reference sentences never spoken. Echo cancellation is load-bearing: without it, the agent's own TTS triggers its VAD and it barges in on itself.

**Hypothetical latency budget.** Target gap ≤800 ms at p50. Allocate: endpointing hangover 250 ms, ASR finalisation after endpoint 80 ms (streaming partials already computed), network and jitter buffer 60 ms, LLM TTFT 250 ms (small/fast model or cached prefix), TTS first audio 120 ms (streaming synthesis of first clause), total $250+80+60+250+120 = 760$ ms — inside budget with 40 ms slack, which p95 variance will eat, so p95 needs its own budget, perhaps 1.2 s, with filler behaviour ("Let me check that…") triggered when predicted gap exceeds ~1 s. Sensitivity: swapping the LLM for a frontier model with 900 ms TTFT blows the budget alone; options are a fast model for first response with frontier model for substance, pre-generated fillers, or accepting a slower, deliberate persona. Conversely, cutting endpointing to 150 ms buys 100 ms but if false-cutoff rate rises from 2% to 6% of turns, users repeat themselves and total task time worsens — the crossover is where marginal latency saved equals marginal repetition cost, measurable in an A/B on task completion, not gap alone. ASR word error rate interacts too: at high WER, clarification turns dominate latency, so a slightly slower, better ASR can reduce end-to-end task time.

**Edge cases and probes.** Numbers, names, and addresses need confirmation strategies (read-back for high-stakes fields) because ASR errors concentrate exactly there; confidence scores per span should trigger targeted clarification, not whole-turn repeats. Background noise and far-field microphones degrade VAD and ASR together — test with recorded noisy audio, not quiet-office demos. Language switching mid-call and code-switching break monolingual ASR/TTS pairing; detect per-turn. LLM timeout mid-response: play a filler, retry once with a smaller model, then offer human handoff with transcript and state — never leave silence, which users read as a dropped call. TTS pronunciation of domain terms needs a lexicon/SSML layer; mispronounced drug or company names destroy trust faster than latency. Recording consent, retention, and PII in transcripts are compliance requirements that shape logging from day one. "Why not a single speech-to-speech model?" — it can win on latency and prosody but loses inspectability, tool-use control, and per-stage fallbacks; choose based on whether you need auditable intermediate text.

**Decision rules.** Budget per stage with p50 and p95 numbers summing to ≤800 ms / ≤1.2 s respectively; instrument each stage separately or you cannot attribute regressions. Enable speculative LLM start only if measured partial-prefix stability exceeds ~85% at your chosen trigger point. Barge-in must cancel audio within 200 ms and log the heard prefix; test it with echo conditions, not headphones only. Trigger filler audio when predicted gap exceeds 1 s; escalate to human after two consecutive low-confidence ASR turns or any high-stakes field failing confirmation twice. Gate model/ASR/TTS swaps on a recorded-audio eval suite measuring gap, false-cutoff rate, WER on domain terms, and task completion — not transcript quality alone.

### Sources

- Radford et al., Robust Speech Recognition via Large-Scale Weak Supervision (Whisper): https://arxiv.org/abs/2212.04356
- Kim et al., Conditional Variational Autoencoder with Adversarial Learning for End-to-End Text-to-Speech (VITS): https://arxiv.org/abs/2106.06103

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

streaming everything, budget per stage

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Barge-in: user speech cancels TTS + generation immediately; state machine for turn-taking. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around streaming everything, budget per stage: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Budget: endpointing ~200ms, ASR partials streaming, LLM first token, TTS first audio — target <800ms response gap. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to streaming everything, budget per stage; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Streaming pipeline with partial hypotheses; speculative LLM start on partial transcript where safe. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on streaming everything, budget per stage.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Voice agent latency pipeline”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is streaming everything, budget per stage. I would start by budget: endpointing ~200ms, ASR partials streaming, LLM first token, TTS first audio — target <800ms response gap. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

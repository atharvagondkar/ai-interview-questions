---
title: Design a memory machine
group: AI Product Manager
order: 3
---
# Design a memory machine

> Category: Product sense · Difficulty: very hard · Company: Not named in source · Status: single report · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design a product that records and recalls a person's life — a 'memory machine'. What do you build, what do you refuse to build, and how does it earn trust?

## Solution

### Points

- Jobs: recall conversations/decisions, health/caregiver support, life journaling — pick one wedge (e.g. professionals' meeting memory) before 'record everything'.
- Consent architecture: visible recording state, bystander consent, per-person/per-place exclusion, local-first storage, user-held keys, deletion that actually deletes derived embeddings.
- False memory risk: show sources/timestamps, mark inference vs verbatim, never present generated summary as fact; correction flow feeds evals.
- Business: subscription for storage+recall quality; never ads on memory data — state it as a trust commitment with audit.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Design a memory machine”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — memory value vs consent, privacy and false recall — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Capture (visible state) -- bystander consent / exclusions
        |
        v
[Local-first store, user-held keys]
        |
        +--> [Embeddings / summaries: inference labelled]
        |              |
        v              v
[Recall query] -> answer + source + timestamp
        |
        +--> Correction / deletion (incl. derived embeddings)
Trust: subscription, no ads on memory data, audit
```

## Deep dive — derivations, edge cases and decision rules

A memory machine fails in two opposite ways: it forgets what mattered, or it remembers — and confidently reconstructs — what should never have been captured. The architecture therefore starts from a retrieval-and-consent budget, not from a microphone. Every stored episode has a capture cost (battery, storage, bystander exposure), an indexing cost (transcription, embeddings, entity resolution), and a recall risk (a fluent summary that merges two meetings into one decision nobody made). A useful formalisation for a recall answer is

$$
\text{Trustworthy recall} = P(\text{right episode}) \times P(\text{faithful extraction}\mid\text{episode}) \times P(\text{user can verify})
$$

Multiplicative form matters: raising retrieval recall from 0.8 to 0.95 does little if faithful extraction is 0.6, and both are wasted if the interface hides timestamps so the user cannot check. Hence verbatim spans, speaker attribution, time ranges and “inferred, not said” labels are core model outputs, not UI garnish. Correction is also data: when a user edits “Priya approved the budget” to “Priya asked for a revised budget”, that correction should invalidate downstream summaries and embeddings derived from the wrong claim, or the machine will re-assert the error next week in new words.

Consent is a graph problem. The wearer consents; a spouse, child, patient, colleague or stranger in a café did not. Per-person and per-place exclusion, visible recording state, automatic pause in sensitive locations, and a bystander deletion path are therefore launch features. Local-first processing changes the threat model: raw audio stays on device, only encrypted, user-keyed segments sync, and search indexes inherit the same deletion semantics. “Delete” must mean audio, transcript, embeddings, summaries and backups within a stated window, with a deletion receipt the user can inspect.

**Hypothetical sensitivity example.** Hypothetically, a professional records 5 hours of meetings weekly. At 16 kbit/s compressed speech that is $5 \times 3600 \times 2000 \approx 36$ MB weekly, trivial; the scarce resource is review attention. Suppose recall queries are 30 weekly, each saving 6 minutes when correct: gross saving $30 \times 6=180$ minutes. If 15% of answers are confidently wrong and each costs 20 minutes to detect and repair, expected repair cost is $30 \times 0.15 \times 20=90$ minutes, halving value. At a 30% confident-wrong rate, repair cost equals 180 minutes and net value is zero before subscription price — break-even is $p^* = 6/20 = 30\%$ under these assumptions, and far lower if one wrong recall enters a contract or medical decision. Sensitivity conclusion: a modest accuracy gain that specifically cuts confident errors beats a large gain in coverage of trivia, and abstaining with “I found two conflicting mentions” preserves value better than guessing.

Edge probes: “Record everything, search later?” Refuse as v1: storage is cheap, consent and false-memory risk are not; start with bounded contexts such as meetings the user hosts. “What about dementia support?” That raises the bar — caregiver access must be explicit, revocable and logged, prompts must not fabricate reassurance, and clinical claims need clinical validation. “Police or employer requests the archive?” User-held keys and minimal server plaintext are the honest answer; a policy promise alone is weaker than architecture. “The user wants a deleted argument back.” Deletion must be real, so warn before destructive action and offer export-before-delete, but do not secretly retain a recoverable copy.

Decision rules: if an answer cannot cite a timestamped span, then label it inference or abstain, never present it as memory. If a context contains non-consenting bystanders who cannot be excluded reliably, then do not record there by default. If confident-wrong recall exceeds 5% on high-stakes slices (money, health, commitments), then block that use case until extraction and verification improve. If deletion cannot propagate to derived embeddings within your stated window, then do not claim deletion — fix the pipeline first. If revenue requires advertising on memory data, then the business model is disqualified, however large the market looks.

### Sources

- MemGPT, tiered memory for LLM systems: https://arxiv.org/abs/2310.08560
- NIST Privacy Framework: https://www.nist.gov/privacy-framework

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

memory value vs consent, privacy and false recall

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around memory value vs consent, privacy and false recall: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Jobs: recall conversations/decisions, health/caregiver support, life journaling — pick one wedge (e.g. professionals' meeting memory) before 'record everything'. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to memory value vs consent, privacy and false recall; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Consent architecture: visible recording state, bystander consent, per-person/per-place exclusion, local-first storage, user-held keys, deletion that actually deletes derived embeddings. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove memory value vs consent, privacy and false recall, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Design a memory machine”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is memory value vs consent, privacy and false recall. I would start by jobs: recall conversations/decisions, health/caregiver support, life journaling — pick one wedge (e.g. professionals' meeting memory) before 'record everything'. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

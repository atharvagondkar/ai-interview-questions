---
title: Connect people with shared interests
group: Forward Deployed Engineering
order: 116
---
# Connect people with shared interests

> Category: Decomposition · Difficulty: medium · Company: Palantir · Status: single report · Sourcename: TechPrep — Palantir decomposition round guide

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design an app that connects people with shared interests (employees inside one company).

## Solution

### Points

- Clarify: employees vs public, opt-in/privacy, what a 'match' should cause (message, event, mentor).
- Entities: User, Interest, UserInterest(strength), Match, Event; matching by overlap weighted by rarity.
- MVP: pick interests, ranked people list, message/event creation; cold start via team/org seeding.
- Safety: block/report, manager visibility rules, no inference of sensitive interests.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is entities, matching, cold start.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Employee opts in --> picks interests (strength per interest)
                        |
                        v
Entities: User | Interest | UserInterest | Match | Event
                        |
                        v
Matching: interest overlap weighted by rarity
cold start seeded from team/org structure
                        |
                        v
Ranked people list --> message or create event
                        |
                        v
Safety: block/report; manager-visibility rules;
no inference of sensitive interests
```

## Deep dive — derivations, edge cases and decision rules

The matching problem is a bipartite graph between employees and interests, and its central difficulty is that common interests carry almost no information. Nearly everyone listing “music” or “travel” tells you little, whereas sharing a rare interest such as restoring film cameras is a strong signal. Weight each interest by inverse document frequency, $\text{idf}(j)=\log(N/n_j)$, where $N$ is opted-in employees and $n_j$ is how many chose interest $j$. Represent a person as a sparse vector $v_u$ with entries combining stated strength $s_{uj}$ and rarity, then rank candidates by cosine similarity:

$$\text{sim}(u,v)=\frac{\sum_j s_{uj}s_{vj}\,\text{idf}(j)^2}{\lVert v_u\rVert\,\lVert v_v\rVert}$$

Squaring the idf term appears because rarity weights both vectors. Pure similarity, however, creates filter bubbles and popularity concentration: a few highly connected people receive every suggestion. Add reciprocal and capacity terms — penalise candidates already shown many times, reward cross-team pairs if the goal is organisational bridging, and require at least one shared interest above a rarity threshold so explanations stay human-readable: “You both chose trail running and chess variants.” Every recommendation should carry its reason, because unexplained people-matching inside a company feels like surveillance.

Cold start is a density problem. With $N$ employees each choosing $k$ interests from a catalogue, expected overlap depends on catalogue granularity. Too coarse and everyone matches everyone; too fine and nobody overlaps. Seed with team, location, and event attendance only where employees have consented to that use, and let new joiners pick from popular-plus-rare prompts rather than a blank box.

**Second worked example (hypothetical).** Imagine, hypothetically, 4,200 opted-in employees. Interest A is chosen by 1,400 people, so $\text{idf}=\log(4200/1400)=\log 3\approx1.10$. Interest B is chosen by 42, so $\text{idf}=\log(100)\approx4.61$. In the squared weighting, B contributes about $(4.61/1.10)^2\approx17.6$ times as much as A for equal strength — the rare shared hobby correctly dominates. Now suppose building event creation costs 6 engineer-weeks hypothetically, and each successful new connection is valued at 0.4 engineer-weeks of retention and collaboration benefit. Break-even needs $6/0.4=15$ incremental successful connections attributable to events rather than profiles alone. If a pilot of 600 users yields only 8 such connections, scale the expected value by adoption before committing: at full adoption the same rate gives about 56, which clears break-even, but only if match quality does not decay outside the pilot's enthusiastic early adopters.

**Edge cases and probes.** Sensitive interests — health, religion, politics, sexuality, union activity — must never be inferred or offered as matching categories, even if users volunteer them elsewhere. Managers must not see who matched, who declined, or who searched; aggregate reporting needs minimum cohort sizes. If a user receives unwanted contact, block and report must remove them from all future rankings immediately, not merely hide one card. Interviewers may probe scale: precompute candidate pairs through an inverted index per interest rather than comparing all $N^2$ pairs, and refresh nightly with incremental updates for new opt-ins. If the company is tiny, say 60 people, admit that a directory plus events beats algorithmic matching.

**Decision rules.** If an interest is chosen by more than 40% of opted-in users, then down-weight it heavily or split it into specific sub-interests. If a candidate has been suggested 10 times without a response, then cool them down for at least 30 days. If opt-in rate is below 15% of employees, then fix trust and onboarding before tuning the ranker. If a match explanation cannot name a shared, consented interest, then do not show the match. If cross-team connection is the stated goal, then require at least half of each user's top-10 suggestions to be outside their immediate team, provided quality thresholds still hold.

### Sources

- [GDPR Article 5 — Principles relating to processing of personal data](https://gdpr-info.eu/art-5-gdpr/)
- [Regulation (EU) 2016/679 (GDPR) — EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

entities, matching, cold start

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around entities, matching, cold start: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Clarify: employees vs public, opt-in/privacy, what a 'match' should cause (message, event, mentor). Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to entities, matching, cold start; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Entities: User, Interest, UserInterest(strength), Match, Event; matching by overlap weighted by rarity. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: MVP: pick interests, ranked people list, message/event creation; cold start via team/org seeding. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where entities, matching, cold start needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Connect people with shared interests”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is entities, matching, cold start. I would start by clarify: employees vs public, opt-in/privacy, what a 'match' should cause (message, event, mentor). I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

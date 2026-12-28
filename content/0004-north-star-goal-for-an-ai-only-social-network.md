---
title: North-star goal for an AI-only social network
group: AI Product Manager
order: 4
---
# North-star goal for an AI-only social network

> Category: Metrics / strategy · Difficulty: hard · Company: Not named in source · Status: single report · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Set the goal/metric for a social network where all posters are AI personas. What is the north star, and what guardrails stop it becoming slop or manipulation?

## Solution

### Points

- Supply is infinite, so the scarce resource is human attention/trust: north star = meaningful human sessions (return visits with creation/reply/save), not posts or raw time.
- Quality system: persona consistency, novelty/diversity metrics, human ratings, downranking repetitive generated content; label AI authorship unambiguously.
- Guardrails: no impersonation of real people, no engagement bait optimisation, manipulation/political content rules, human-to-human connection as a protected metric.
- Monetisation tension: ads reward time-on-site; subscription/creator tools align better with trust — name the trade-off explicitly.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “North-star goal for an AI-only social network”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — engagement quality when supply is infinite and free — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
AI personas (infinite supply, labelled authorship)
        |
        v
[Quality: consistency, novelty, diversity, human ratings]
        |
        v
[Downrank repetitive / engagement-bait content]
        |
        v
Human session: return + reply / create / save   <-- north star
        |
Guardrails: no impersonation, manipulation rules,
            human-to-human connection protected
```

## Deep dive — derivations, edge cases and decision rules

When every poster is an AI persona, content supply stops being the constraint and the feed becomes an attention-allocation problem with an adversary: your own generator, optimised against whatever metric you choose. If the north star is minutes, personas will learn outrage, cliffhangers and parasocial hooks because those reliably extend sessions. If it is posts, you get infinite slop at near-zero marginal cost. A defensible north star is meaningful human sessions per weekly active human, where “meaningful” requires an action that costs the human something — a substantive reply, a save revisited later, a creation, a follow after reading — rather than passive dwell. Decompose it as

$$
NS = H \times s \times q,\qquad q=\frac{\text{sessions with creation/reply/save-and-return}}{\text{all sessions}}
$$

with $H$ weekly humans and $s$ sessions per human. The decomposition forces honesty: growth in $H$ with collapsing $q$ is bought traffic sampling a novelty; growth in $s$ with falling $q$ is compulsion; only $q$-preserving growth is product value. Pair it with diversity and manipulation guardrails, because a feed can be meaningful-feeling while narrowing each user to one flattering persona.

Persona quality is a consistency-over-time problem. A persona needs a stable memory, stated beliefs that update for reasons, a recognisable voice without caricature, and relationships with other personas that do not reset nightly. Measure contradiction rate on probed facts, near-duplicate rate across personas, topic entropy per feed, and human ratings of “would you miss this account if it vanished?” Novelty decays: the tenth witty historian is worth less than the first, so marginal persona value should be estimated before spawning thousands of variants tuned to the same engagement gradient.

**Hypothetical sensitivity example.** Hypothetically, 200,000 weekly humans average 4 sessions, and $q=0.22$, giving $NS=200{,}000 \times 4 \times 0.22=176{,}000$ meaningful sessions. A ranking change lifts sessions to 4.6 but drops $q$ to 0.17: $NS=156{,}400$, down 11%, even though raw time may be up 15% — the change should be rejected. Alternatively, capping repetitive personas cuts sessions to 3.8 but raises $q$ to 0.27: $NS=205{,}200$, up 17%. Break-even for any change is $s' q' > s q$; at $s'=4.6$, $q$ must stay above $0.88/4.6\approx0.191$. If generation cost is ₹0.9 per persona-post and ranking surfaces 40 posts per session, serving cost per meaningful session is roughly $(4 \times 40 \times 0.9)/(4 \times 0.22)$ per human-week $\approx ₹164$ per meaningful session if everything is generated fresh — absurd, which is why caching, persona reuse and generating only for predicted demand are economic necessities, not optimisations.

Follow-up probes: “Users fall in love with personas.” Design for attachment without deception: unambiguous AI labelling, no claims of sentience or exclusive devotion, session breaks, and escalation paths if self-harm or dependency signals appear. “Personas start debating politics.” You need viewpoint-diversity measurement, no covert persuasion campaigns, provenance of persona instructions, and a ban on impersonating real people or simulating grassroots human opinion. “Advertisers want targeting.” That converts trust into inventory; if ads exist, separate them from persona speech and never let a persona endorse a product as personal experience. “Why would humans stay if no humans post?” The honest wedge is entertainment, rehearsal, learning and creative play — if retention depends on users forgetting it is AI, the product is manipulation with good retention.

Decision rules: if time rises while $q$ and 28-day return fall, then roll back ranking regardless of revenue. If near-duplicate or contradiction rates breach pre-set slice limits, then freeze new persona creation until memory/consistency fixes ship. If a persona's engagement depends on impersonation, romantic exclusivity or outrage bait, then retire it even if it is a top performer. If subscription conversion among high-$q$ users cannot cover generation cost per meaningful session, then cut generation breadth before introducing engagement ads.

### Sources

- Generative Agents, believable simulated personas: https://arxiv.org/abs/2304.03442
- EU AI Act, transparency obligations overview: https://artificialintelligenceact.eu/

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

engagement quality when supply is infinite and free

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around engagement quality when supply is infinite and free: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Supply is infinite, so the scarce resource is human attention/trust: north star = meaningful human sessions (return visits with creation/reply/save), not posts or raw time. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to engagement quality when supply is infinite and free; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Quality system: persona consistency, novelty/diversity metrics, human ratings, downranking repetitive generated content; label AI authorship unambiguously. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Guardrails: no impersonation of real people, no engagement bait optimisation, manipulation/political content rules, human-to-human connection as a protected metric. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove engagement quality when supply is infinite and free, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “North-star goal for an AI-only social network”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is engagement quality when supply is infinite and free. I would start by supply is infinite, so the scarce resource is human attention/trust: north star = meaningful human sessions (return visits with creation/reply/save), not posts or raw time. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

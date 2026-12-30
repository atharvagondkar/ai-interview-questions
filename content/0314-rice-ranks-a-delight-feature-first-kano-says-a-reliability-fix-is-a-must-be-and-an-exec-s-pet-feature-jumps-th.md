---
title: 'RICE ranks a delight feature first, Kano says a reliability fix is a must-be, and an exec''s pet feature jumps the queue: defend your roadmap and your overrides'
group: Product Manager
order: 314
---
# RICE ranks a delight feature first, Kano says a reliability fix is a must-be, and an exec's pet feature jumps the queue: defend your roadmap and your overrides

> Category: Prioritisation / execution · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: the seed post that triggered this question (Malay Krishna, 2026-12-29) lists six frameworks in an image that was not text-verifiable and is not reconstructed here; its course promotion is ignored. Framework definitions below follow primary sources (Intercom for RICE, Kano et al. for Kano); LinkedIn framework lists and when-to-use tips are author claims, not norms. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Your roadmap review has three contenders for one team-quarter. RICE ranks a delight feature first by a wide margin. Customer evidence says a reliability fix is a Kano must-be: users do not praise it, but its absence generates complaints and churn. An executive's pet feature, with weak user evidence, is being pushed to jump the queue. Defend your roadmap: what ships, in what order, what slips, and how do you handle the override pressure without fudging the scores?

## Angle

Frameworks answer different questions — RICE sequences return, Kano classifies satisfaction asymmetry, neither sets strategy or absorbs political cost: ring-fence the must-be, sensitivity-test the RICE winner, price the pet feature as an explicit override with a named owner and a visible not-doing list, and never reverse-engineer inputs to make the spreadsheet agree with the room.

## Model solution — key points

- Start by separating the three decisions the room is conflating. Strategy: what outcome is this team-quarter for, and what is explicitly not being done? Classification: which items are must-be table stakes whose absence destroys satisfaction regardless of delight elsewhere? Sequencing: among discretionary items, which returns most per unit effort? RICE only answers the third question, and only if the list and strategy already exist — the strongest published counterpoint to RICE is precisely that it assumes someone already chose what goes on the list, ignores platform and compliance work, scores features in isolation, and can be reverse-engineered to justify a pre-decided answer. Naming which question each framework answers is the first act of defence; most roadmap fights are category errors wearing scores.

- Handle the Kano must-be outside the RICE ranking. In Kano's model, must-be attributes cause dissatisfaction when absent and no satisfaction when present; attractive attributes delight when present and do not dissatisfy when absent; one-dimensional attributes scale both ways. A reliability fix that is genuinely must-be therefore scores badly on any return-per-effort ranking built from upside — its value is avoided churn, avoided support cost and preserved trust, which RICE Impact scales capture poorly. The correct treatment is ring-fencing: must-be and table-stakes work gets a protected capacity bucket sized from evidence (complaint volume, churn correlation, error budgets, contractual commitments), sequenced by risk, not by competing against delight features on delight's home metric. Intercom's own RICE guidance concedes the override logic: scores are not a hard-and-fast rule, and dependencies and table-stakes features are legitimate override reasons. Cite the primary source, not a listicle, when the room pushes back.

- Interrogate the RICE winner instead of worshipping it. RICE is Reach × Impact × Confidence ÷ Effort, with Intercom's original scales — Impact 3/2/1/0.5/0.25, Confidence 100/80/50 percent, Effort in person-months. Every input except Effort is an estimate, so present the ranking with sensitivity: which single input, moved within its honest range, flips the order? If the delight feature wins only at 80 percent confidence while the evidence supports 50, the ranking is a coin toss dressed as arithmetic. Show ranges, name the flip points, and state what cheapest evidence would raise confidence — a prototype test, a concierge run, usage data from an adjacent surface — before committing a quarter. A higher RICE score does not automatically make a feature the right choice; the customer problem and the assumptions behind the estimates need validation first. That caveat, plus sensitivity, converts RICE from score theatre into a structured argument.

- Price the exec's pet feature as an override, in the open. Do not inflate its Reach or Confidence to make it win; fudged inputs destroy the instrument for every future decision and are usually visible. Instead, run it through the same scoring honestly, show where it ranks, and then make the override explicit: if leadership wants it in, it displaces a named item, the displaced item's cost is stated, the decision owner is named, and the rationale — strategic bet, key-account commitment, regulatory anticipation, exec conviction — is written in an override log with a review date and the evidence that would prove it right or wrong. Overrides are legitimate; undocumented overrides paid for by silently slipping must-be work are not. If the pet feature is genuinely a strategic bet, it belongs in a strategy bucket judged on option value and learning, not smuggled into a return ranking it cannot win honestly.

- Publish the not-doing list with owners. The roadmap defence is incomplete until the room sees what slips, who owns each trade-off, and what trigger would revisit it. Structure the quarter as buckets with explicit shares — for example, must-be/reliability ring-fence, highest-return discretionary work sequenced by sensitivity-tested RICE, and a capped strategic/override bucket — with the percentages argued from churn risk, strategy and team capacity rather than copied from a framework post. Percentages quoted in posts are author claims, not norms; your bucket sizes must be derived from your error budget, complaint and churn evidence, and commitments. Every item outside the buckets is on the not-doing list by name, so "just squeeze it in" has a visible price.

- Communicate in decision language, not framework language. Stakeholders do not need a Kano lecture; they need: reliability is table stakes, its absence is costing measurable churn, so it is protected first; the delight feature is the best discretionary return but its ranking hinges on one unvalidated assumption, so we buy that evidence in week one before full commitment; the pet feature can go in only by displacing X, here is what X was worth, and here is the log entry if you choose to pay it. Frameworks gave the starting structure and the vocabulary; judgement — bucket sizes, flip points, override pricing — made the decision. That is the difference between knowing frameworks and being a PM, and it is exactly what the interviewer is testing.

$$ \text{RICE} = \frac{\text{Reach} \times \text{Impact} \times \text{Confidence}}{\text{Effort}} \qquad \text{must-be value} \approx \text{avoided churn} + \text{avoided support cost} \;\;(\text{not upside Impact}) $$

## Diagram

```text
Three questions, three tools — do not let one score answer all three
strategy:   what is this quarter for? what are we NOT doing?   (judgement)
classify:   Kano must-be -> ring-fenced bucket, sequenced by risk/churn
sequence:   RICE + sensitivity -> discretionary return, flip points named
override:   exec pet feature -> honest score, explicit displacement,
            named owner, override log, review date, kill evidence
output:     buckets + not-doing list + owners + revisit triggers
```

## Worked example

Hypothetical worked example (illustrative numbers only): the delight feature scores Reach 40,000 users/quarter, Impact 2, Confidence 80%, Effort 2 person-months, for RICE 32,000; the reliability fix scores Reach 40,000, Impact 0.5 (nobody delights in absence of failure), Confidence 100%, Effort 3, for RICE about 6,700; the pet feature scores Reach 5,000, Impact 1, Confidence 50%, Effort 4, for RICE 625. Sensitivity: if delight Confidence is honestly 50% — the feature rests on an untested behaviour assumption — its RICE falls to 20,000, still first among discretionary items, so sequencing survives; the flip point is Confidence below about 17%, which nobody believes, so the ranking is robust and you can say so. The reliability fix is not compared on that scale at all: hypothetical evidence shows failure-affected accounts churn at twice the baseline rate and generate 18% of support tickets, so it is ring-fenced first as must-be, sequenced by failure severity. The pet feature is presented at its honest 625 with the displacement named: inserting it slips the delight feature by a month and consumes the entire strategic bucket; if the exec still wants it, the override log records owner, rationale, displaced work and a six-week evidence review. Numbers invented; the transferable defence is classification before sequencing, sensitivity before commitment, and overrides priced in the open instead of inputs fudged in private.

## Alternates

- **Pure RICE order, delight first, reliability when it scores** — Wins only if the reliability issue is genuinely one-dimensional rather than must-be and churn evidence is weak; loses catastrophically when absence-driven dissatisfaction compounds while the team polishes delight on a leaking base.
- **Exec feature first to bank political capital** — Wins if it is a real strategic or key-account commitment with a deadline the team cannot see; loses as a default, because unpriced overrides teach the organisation that scores are negotiable and evidence is optional.
- **Split the quarter three ways so everyone gets something** — Wins as short-term peace; loses on outcomes, because must-be work half-done still dissatisfies, the delight feature ships too thin to test its assumption, and the pet feature consumes review attention out of proportion to value.

## Traps

- Fudging Reach, Impact or Confidence so the spreadsheet ratifies the room's preference; reverse-engineered scores are score theatre and destroy the instrument.
- Letting a must-be compete on upside Impact, where its avoided-churn value is structurally invisible; classification precedes sequencing.
- Presenting point scores to two decimal places from guessed inputs with no sensitivity or flip points — false precision.
- Applying RICE to a strategy question: the ranking assumes the list and strategy already exist; it cannot tell you whether these are the right three contenders.
- Absorbing the override silently by slipping reliability work; undocumented displacement is how must-be debt accumulates.
- Reciting framework definitions (RICE formula, Kano categories, MoSCoW labels) without bucket sizes, owners, a not-doing list and revisit triggers; structure is not a decision.

## Follow-ups

**1. How do you prove the reliability fix is must-be and not just unglamorous?** Kano classification needs evidence: functional/dysfunctional survey pairs, complaint and churn analysis comparing failure-affected versus unaffected cohorts, support-ticket share, and win/loss or renewal data. If absence dissatisfies and presence does not delight, it is must-be; if satisfaction scales with reliability level, it is one-dimensional and can compete on return.

**2. The exec insists, no log, just do it. What then?** Escalate the trade-off, not the argument: confirm in writing what slips, who owns the displaced outcome, and the review date; if they refuse even that, you have a governance problem to raise through your manager with the priced displacement attached. Still do not fudge the scores — an honest record protects the team and the next roadmap.

**3. When is RICE the wrong tool entirely?** Zero-data early stage where inputs are guesses, strategic or vision-led bets whose value is optionality, regulatory/compliance and platform work, and rooms where alignment already exists — there RICE adds false precision, not clarity. Use it to prioritise options, not to justify decisions already made.

**4. MoSCoW, WSJF, ICE — would another framework settle this?** No; they answer adjacent questions. MoSCoW scopes a fixed-date release (and collapses when everything is a Must), WSJF sequences by cost of delay where delay cost is real and estimable, ICE is a lighter growth-triage score. Combining is legitimate — Kano to classify, RICE to sequence within buckets, MoSCoW to scope the release — as long as confidence and value are not double-counted across passes.

**5. How do you size the must-be ring-fence without a magic percentage?** From the damage rate: error-budget burn, churn differential, support cost and contractual exposure, reviewed quarterly. If must-be demand chronically exceeds the bucket, that is a product-health finding to escalate, not a sizing error to hide.

**6. What do you do when two frameworks disagree after honest inputs?** Treat disagreement as information: it usually means classification and sequencing are being conflated, or an assumption differs between the two passes. Surface the differing assumption, buy the cheapest evidence that resolves it, and document the override if you proceed anyway.

## Rubric (/100)

| Dimension | Points | What earns them |
|---|---:|---|
| Framing | 20 | Separates strategy, classification and sequencing; names which question each framework answers |
| Must-be treatment | 20 | Ring-fences Kano must-be on avoided-churn evidence; does not let it compete on upside Impact |
| RICE discipline | 20 | Correct formula/scales, sensitivity and flip points, confidence evidence plan |
| Override handling | 20 | Honest score, priced displacement, named owner, override log, review/kill evidence; no fudged inputs |
| Roadmap output | 20 | Buckets derived from evidence, not-doing list, owners, revisit triggers, decision-language communication |

## Closing

I would defend the roadmap by refusing to let one score answer three different questions. The reliability fix is classified before anything is sequenced: if the evidence shows a Kano must-be, its value is avoided churn and support cost, so it is ring-fenced and ordered by risk, not made to compete against delight on upside Impact. The delight feature keeps its RICE win only after sensitivity shows which input the ranking hinges on and what evidence would raise confidence. The exec's pet feature is scored honestly, and if leadership still wants it, it enters as a priced override — named displacement, named owner, log entry, review date — never by inflating Reach or Confidence until the spreadsheet agrees. The output is buckets sized from damage and strategy, a visible not-doing list, and owners for every trade-off. Frameworks supplied the starting structure; the judgement about classification, flip points and override cost is the actual PM work.

## Sources

- Malay Krishna, 2026-12-29, https://lnkd.in/p/ddwqPRnn — seed trigger only: frameworks as starting structure, not the answer; six frameworks image-only, not reconstructed; course promotion ignored.
- Primary: Sean McBride, Intercom, "RICE: Simple prioritization for product managers", https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/ — original scales and McBride's own caveat that scores are not a hard-and-fast rule; dependencies and table-stakes features as override reasons.
- Primary: Kano, Seraku, Takahashi & Tsuji (1984), "Attractive quality and must-be quality", *Journal of the Japanese Society for Quality Control* 14(2): 39–48, DOI 10.20684/quality.14.2_147 (original in Japanese; practitioner questionnaire method via Berger et al. 1993).
- Creator evidence, author claims unverified: Aakash Gupta on framework selection by question, https://www.linkedin.com/posts/aagupta_knowing-20-product-management-frameworks-activity-7509457603996041216-QD2e (text widely copied; cite this instance); Hustle Badger (organisation, slug-derived), "RICE is not a strategy", https://www.linkedin.com/posts/hustle-badger_rice-is-not-a-strategy-8-problems-with-activity-7498665772848746497-msn4 ; Sidhant Sushil, "When NOT to Use RICE", https://www.linkedin.com/posts/sidhantsushil_day-5-and-now-unable-to-move-to-day-6-without-activity-7425418025228611584-t8_5 ; Lalit Tak on MoSCoW/RICE/Kano as different lenses, https://www.linkedin.com/posts/lalit-tak_productmanagement-productthinking-productstrategy-activity-7506540161044979712-XxUx .

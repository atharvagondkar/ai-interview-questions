---
title: 'Design an AI analytics copilot where dashboards aren''t trusted'
group: AI Product Manager
order: 266
---
# Design an AI analytics copilot where dashboards aren't trusted

> Category: AI PM product sense / analytics strategy · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified; worked numbers are hypothetical and labelled as such.

## Prompt

Your company has dashboards nobody trusts and analysts drowning in ad-hoc requests. Leadership wants an AI analytics copilot. Design it: who is it for first, what does v1 answer versus refuse, how do you sequence metric modelling when teams disagree on definitions, how do you handle autonomy (answer, explain, recommend, alert), build versus buy versus embed, and how do you prove trust is increasing rather than just usage?

## Angle

the copilot is a trust-repair product; definitions and answer tiers come before chat

## Model solution — key points

- Diagnose distrust before designing: audit the top dashboards and metrics for definition conflicts, stale pipelines and silent restatements; interview executives and analysts on which numbers they re-check by hand. If three teams report three revenue figures, the product problem is definition authority, and a chatbot over it makes fragmentation fluent.
- Pick a beachhead: one function with recurring, decision-linked questions and a willing metric owner. V1 answers certified questions only — governed metrics with agreed definitions, evidence bundle on every answer (definition, filters, as-of, lineage) — plus labelled exploratory mode and one-click analyst escalation for everything else. Refusal is a designed behaviour, not a failure.
- Sequence modelling by demand: mine analyst tickets for asked-question frequency times decision value; model those metrics first with named owners and certification states; publish the backlog so teams see when their metric becomes answerable. Log refused and exploratory questions as the prioritisation signal for the next modelling tranche.
- Climb the autonomy ladder with gates: answer certified lookups, then explain movements with decomposition and statistical caveats, then recommend actions, then proactive alerts. Each rung needs its own accuracy and trust gate; unprompted wrong alerts burn trust faster than slow answers earn it.
- Build vs buy vs embed on where semantics live: if metrics already modelled in the warehouse or BI tool, embed its native copilot and invest in definitions and evals; build a standalone agent only to span estates or control evidence/audit. Either way the semantic layer and definition governance are your asset; chat is a surface.
- Prove trust, not usage: sampled human grading of answer correctness, correction rate, escalation rate by question class, repeat decision use, and whether executives cite copilot numbers without analyst re-checks. Usage rising while corrections rise is failure with good marketing.
- Price the economics: cost per correct answer including warehouse scan and analyst review; choose pricing (seats, credits, answered questions) that does not reward vague expensive questions. Show leadership the coverage curve: what share of demand each modelling tranche unlocks.
- Governance operating model: definition owners, certification lifecycle, change communication when definitions move, freshness SLAs with warn/degrade/refuse behaviour, and a visible correction process when the copilot is wrong — how users report, how owners fix, how affected answers are flagged.

## Diagram

```text
Demand audit: tickets, dashboards, definition conflicts
        |
        v
Beachhead function + certified metric set with owners
        |
        v
Answer tiers: certified / labelled exploratory / escalate
        |
        v
Autonomy ladder with per-rung trust gates
        |
        v
Evidence bundle + feedback to definition owners
        |
        v
Trust dashboard: correctness, corrections, repeat decision use
```

## Worked example

Hypothetical worked example (illustrative numbers only). Ticket analysis (hypothetical) finds 4,000 monthly requests, 55% covered by 30 recurring metrics, and revenue defined three ways across sales, finance and product. V1 ships for the sales function: 30 certified metrics after finance and sales agree one revenue definition with the others labelled as variants, exploratory mode watermarked, escalation to analysts preserved. Hypothetical quarter-one results: 48% of requests self-served, sampled certified-answer correctness 98.8%, correction rate falling month on month, analyst time shifted from lookups to modelling the next 20 metrics covering another 18% of demand. Leadership asks for proactive alerts; the PM shows explain-rung accuracy still below gate and ships alerts only for two metrics with proven anomaly precision. Trust evidence, not launch applause, sets the roadmap.

## Alternates

- **Buy the BI vendor's copilot wholesale.** Fastest if LookML/semantic models already exist; risk is inheriting ungoverned definitions and weak evidence UX. Still requires the definition audit and trust metrics.
- **Analyst-assist first, self-service later.** Copilot drafts queries for analysts who verify; builds golden sets and definitions with lower trust risk, slower executive payoff. Good when definition conflict is severe.
- **Templates and certified packs before chat.** Fixed governed reports with natural-language filters; less magical, highly trusted. A credible v1 when data foundations are weak.

## Traps

- Launching free-form text-to-SQL over raw tables because the demo answers everything.
- Identical-looking certified and exploratory answers, so users cannot calibrate trust.
- Measuring questions asked while correction and re-check rates climb.
- Letting each team keep its own definition inside prompts.
- Enabling recommendations and alerts before explain-rung accuracy passes a gate.
- No owner or correction process when the copilot publishes a wrong number.

## Follow-ups

**1. Executives demand it answers everything at launch. Response?**
Show the demand coverage curve and error-cost of ungoverned answers; offer certified-first with labelled exploration, escalation and a dated modelling roadmap.

**2. Teams refuse to agree one revenue definition. Now what?**
Name variants explicitly with owners and use cases, certify one for executive reporting, label every answer with the variant used; disagreement becomes visible instead of hidden.

**3. How do you sequence modelling with limited data-team capacity?**
Frequency times decision value from ticket mining, beachhead function first, refused-question logs reprioritising each tranche.

**4. Build or buy?**
Where semantics and access control already live decides; buy/embed the surface, own definitions, evals and trust instrumentation either way.

**5. What is your north-star metric?**
Correct self-served decisions: sampled correctness times repeat decision use, guarded by correction rate and cost per correct answer.

**6. The copilot gives a wrong board number. Playbook?**
Evidence bundle identifies data, definition or interpretation failure; owner correction, affected-answer flagging, user notice, eval case added, autonomy rung reviewed.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Distrust diagnosis and definition authority | 20 |
| Beachhead, answer tiers and refusal design | 20 |
| Modelling sequencing and coverage economics | 15 |
| Autonomy ladder with trust gates | 15 |
| Build vs buy vs embed reasoning | 10 |
| Trust metrics and cost per correct answer | 20 |

## Closing

I would not start with the chatbot; I would start with why dashboards are not trusted, because the copilot inherits that distrust at higher speed. V1 serves one function with certified metrics, agreed definitions and evidence on every answer, labels exploration honestly, and escalates the rest to analysts. Modelling follows measured demand with named owners, autonomy climbs one gated rung at a time, and success is proven by sampled correctness, falling corrections and executives citing numbers without re-checking — not by questions asked. That is how a copilot repairs trust instead of automating its absence.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Sajjad M Khan, 2026-12-27, seed post: an AI analytics platform is not LLM + database (governed foundation, semantic layer, validated queries, analytical correctness, access control, monitoring) — https://lnkd.in/p/dGPHwT6d (author claims unverified)
- Narendran Poyyamozhi, date not verified in snippet, metric fragmentation across teams; audit top KPIs and govern definitions before scaling AI access — https://www.linkedin.com/posts/narendranpoyyamozhi_your-ai-analytics-tool-just-told-marketing-activity-7453046271696650240-Y23w (author claims unverified)
- Kay Iversen, date not verified in snippet, build semantics over the warehouse vs map to a governed ontology; build-vs-buy frame — https://www.linkedin.com/posts/kay-iversen-a0ba4a_ai-agents-need-a-trusted-semantic-layer-to-activity-7478442110787047425-IXy- (author claims unverified)
- Mohan Krishna M., date not verified in snippet, beyond governed data: validity, authority, confidence, materiality and action limits for agents — https://www.linkedin.com/posts/mohankrishnamannava_semanticlayer-agenticai-aianalytics-activity-7528527776019230721-2abG (author claims unverified)
- Benoit Perigaud, 2026-04-09, dbt Semantic Layer vs text-to-SQL benchmark; vendor-run, small sample, directional only — https://www.linkedin.com/posts/benoit-perigaud_in-2023-we-asked-gpt-4-to-answer-the-same-activity-7447951597831090176-NR-V (author claims unverified)

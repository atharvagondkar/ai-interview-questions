---
title: 'Deals arrive ''inbound'' with no tracked touches: measure dark-funnel influence honestly'
group: AI Product Manager
order: 275
---
# Deals arrive 'inbound' with no tracked touches: measure dark-funnel influence honestly

> Category: Dark funnel / pre-pipeline measurement / GTM analytics · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Vendor statistics in sources are vendor-reported and non-general; author claims are labelled.

## Prompt

Your enterprise AI product keeps winning deals that CRM calls inbound or direct, with no tracked marketing touches, while dashboards credit search. Leadership asks what actually created this pipeline and whether to shift budget into the channels the dashboard rewards. Design how you would discover and measure pre-pipeline, dark-funnel influence — shortlist formation, committee consensus, word of mouth — and state clearly which attribution claims you refuse to make.

## Angle

the dashboard sees the last tracked touch; the shortlist was formed where you cannot track

## Model solution — key points

- Name the blind spot precisely. Tracked attribution only sees identified, consented, instrumented touches. Pre-pipeline influence happens in peer conversations, communities, podcasts, internal champions forwarding content, and AI-assisted comparison — the dark funnel. When CRM says inbound/direct, it usually means 'first tracked touch', not 'first influence'. Budget shifted purely to dashboard winners starves the activity that put you on the shortlist those channels later harvest.
- Use external stats only as directional context, labelled. Vendor-reported journey figures (long cycles, most time before pipeline — noting pipeline starts at SQL so the share includes MQL-to-SQL; buyer surveys finding favourites formed before first contact) justify investigating dark influence. They are non-general, from vendor customers or surveys, with different definitions. They never prove your pipeline came from any specific channel.
- Instrument self-reported attribution everywhere it is cheap: required open-text 'how did you first hear about us' on demo/pilot forms, a mandatory discovery question in first sales calls, and win/loss interviews asking when the shortlist formed and who influenced it. Code answers into a stable taxonomy (peer, community, content, event, search, AI answer, existing relationship) with verbatim retained. Response quality beats field quantity; audit coding monthly.
- Measure account-level leading indicators, not lead theatre: ICP account coverage and committee breadth of engagement, repeat visits from target accounts (company-level signals labelled as identification, not intent proof), content forwarded inside accounts where observable, branded and category search lift, direct traffic from target-account cohorts, and shortlist presence rate in win/loss. Slice by ICP fit so vanity engagement from wrong audiences cannot masquerade as influence.
- Triangulate and report disagreement. Software attribution, self-reported data, and cohort/holdout comparisons will disagree — that disagreement is information about the dark share. Report influenced pipeline separately from sourced, show self-reported mix beside software mix, and track whether exposed account cohorts create pipeline at higher rates over lagged windows. Never average three methods into one confident percentage.
- Design for the committee, not the clicker. Buying groups stall on internal consensus, so measure and create consensus assets: security/compliance pack, ROI model, reference architecture, eval results — and track which accounts consume them across multiple stakeholders. A champion forwarding your security pack to risk and finance is dark-funnel influence you can partially observe through account-level asset engagement, without claiming it caused the deal.
- Account for AI in buying without hype. Source-reported buyer research suggests AI use peaks mid-evaluation for comparison after shortlists form, with existing knowledge and internal discussion shaping perception most. So be findable and comparable in AI answers — clear docs, pricing/security transparency, honest comparisons — while expecting prior familiarity, not AI search, to earn the shortlist slot. Measure AI-referred and AI-mentioned share in self-reported data as its own code.
- State refused claims in writing to leadership: no channel-level incremental ROI without holdout evidence; no 'X% of pipeline from thought leadership' from multi-touch alone; no treating a company-page impression or account visit as intent or causation; no merging vendor benchmark percentages with your funnel. Offer instead: leading-indicator trends, cohort comparisons with uncertainty, self-reported mix, and pre-registered budget-shift tests with lag and kill rules.

## Diagram

```text
Dark funnel: shortlist forms before trackable signals
        |
        v
MQL to SQL: consensus across the buying group
        |
        v
Buying window: funded priority + budget owner
        |
        v
Pilot readout -> procurement -> closed-won
```

## Worked example

Hypothetical numbers, labelled as such: last two quarters, 60 qualified opportunities; software attribution says Search 55%, Direct 30%, LinkedIn 5%, Other 10%. Self-reported first-heard on the same 60 (92% captured) says Peer/community 34%, Content/thought leadership 27%, Event 12%, Search 15%, AI answer 7%, Existing relationship 5%. Win/loss interviews on 20 deals find the winner was on the initial shortlist in most cases and first seller contact happened after internal discussion. Interpretation: search is harvesting demand created elsewhere; shifting budget from content/community into search would likely shrink future branded search itself. Test instead: hold content/community spend, add exposed-vs-control account comparison over two quarters, judge on ICP committee engagement, self-reported mix stability and influenced pipeline — not next month's MQLs.

## Alternates

- **Triangulated account-level measurement system.** Wins when deal volume and account count support cohorts and self-reported capture: durable, Finance-auditable, improves budget decisions over quarters. Loses on speed — first credible read needs lag, so leadership must accept leading indicators meanwhile.
- **Lightweight self-reported + win/loss only.** Wins for small teams/deal counts where holdouts are underpowered: cheap, fast, surfaces dark channels qualitatively. Loses causal strength; budget claims must stay modest and directional, with spend caps reflecting weaker evidence.

## Traps

- Treating CRM 'inbound/direct' as origin rather than first tracked touch, then funding only what the dashboard can see.
- Quoting vendor percentages (81% pre-pipeline, shortlist stats) as your funnel's facts; they are vendor-reported, non-general, definition-dependent.
- Merging software, self-reported and holdout figures into one attribution percentage, or reporting influenced as sourced pipeline.
- Counting company-level visits or page impressions as intent/causation, or optimising engagement volume without ICP-fit slicing.
- Assuming AI search creates shortlist slots, when source-reported research suggests comparison happens after shortlists form.

## Follow-ups

**1. Leadership wants a single channel ROI table. What do you hand them instead?**
Layered report: spend, leading indicators by ICP account cohort, self-reported mix, influenced vs sourced pipeline with lag, model-attributed revenue labelled, incremental estimate only where holdout exists — plus refused claims listed.

**2. Self-reported answers are messy free text. How do you make them decision-grade?**
Stable taxonomy, verbatim retained, double-coding sample for consistency, capture-rate target, sales-call prompt standardised. Messy but coded consistently beats precise software fiction about dark channels.

**3. How do you measure committee consensus forming before contact?**
Account-level breadth: distinct stakeholder functions engaging, consensus-asset consumption across roles, champion-reported internal sharing in discovery, shortlist presence in win/loss. Proxies labelled as proxies, never as proof of consensus.

**4. Budget must move somewhere this quarter. What shift is defensible?**
Small, reversible, pre-registered shifts with lagged judgement: protect creation channels feeding self-reported demand, test capture efficiency separately, never zero a creation channel on last-click evidence alone.

**5. Privacy/consent limits account identification. Does measurement collapse?**
No: aggregate cohort signals, self-reported data, win/loss, branded-search lift and holdouts survive without person-level tracking. Design consent-first; identification coverage is a caveat, not a licence to over-claim.

**6. What would convince you dark-funnel spend is NOT working?**
Flat ICP committee engagement, absent self-reported mentions, no exposed-cohort pipeline lift after agreed lag, poor engager fit. Pre-register those kill signals so the programme can actually fail.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Claim labelling (attributed vs incremental vs profit) | 30 |
| Triangulated measurement design | 25 |
| Lag, leading indicators and kill criteria | 20 |
| Stakeholder handling (Finance, Sales, RevOps) | 15 |
| Honesty on vendor-reported, non-general stats | 10 |

## Closing

I would tell leadership the dashboard is measuring the harvest, not the planting. CRM calling a deal inbound usually means first tracked touch, while the shortlist formed earlier through peers, community, content and internal champion conversations we cannot instrument. Vendor journey statistics support investigating that dark funnel, but I would label them directional and never present them as our funnel. Instead I would instrument self-reported discovery on every conversion and first call, run win and loss interviews on when shortlists formed, and track account-level committee engagement and influenced pipeline with explicit lag. Then I would triangulate software, self-reported and cohort evidence, report where they disagree, and refuse channel-level incremental ROI claims without holdout evidence. Budget shifts would be small, reversible and pre-registered, not a wholesale move into whatever last-click rewards. Over time that gives leadership a truer picture of demand creation, protects the channels that build shortlists, and still leaves room to cut spend that cannot show influence.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Practice-style question built from Andrei Zinkevich, LinkedIn post 2026-04-30 (seed: pre-pipeline journey, vendor stats labelled) with similar posts by Chris Walker (dark social vs software attribution), Justin Rowe (triangulation), Kerry Cunningham (shortlist/consensus, AI-use vs discovery) and Carol Howley (6sense buyer research). No company attribution; stats source-reported, vendor-reported and non-general.
- Source: https://www.linkedin.com/posts/chriswalker171_revenue-attribution-sales-activity-7138525823707320320-5-cn

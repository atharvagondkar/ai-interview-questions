---
title: 'Three AI PM job descriptions, three different bars: decode must-haves vs wish-list, stratify by role family, and say which proof artefact wins each'
group: AI Product Manager
order: 300
---
# Three AI PM job descriptions, three different bars: decode must-haves vs wish-list, stratify by role family, and say which proof artefact wins each

> Category: JD analysis / role-family stratification · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Seed/sample claims author-claimed/unverified; hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

An interviewer shows you three current postings: a core/model PM role at a frontier lab asking for eval ownership and researcher partnership; a platform/API PM role asking for tool-use, golden datasets and judges; and a forward-deployed PM role explicitly naming Python, SQL and regression gates. A candidate has read creator posts claiming 'AI PMs must now prototype and code' and prepared the same portfolio for all three. Decode each posting — gate vs signal vs boilerplate — explain why the pooled claim misleads, and say what proof artefact and preparation each role actually rewards.

## Angle

stratify before counting: the same skill line is a gate in one family, a differentiator in another and absent in a third; denominators per stratum, coding rules written first, wish-list detection by level contradiction

## Model solution — key points

- Name the sampling frame before interpreting anything. Title variants (many AI PM roles are titled plain Product Manager), company type, level, location and date window decide what a posting can prove. One posting proves that one team wrote one text on one date; a claim about 'AI PM' needs a sample with denominators per role family — core/model, platform/API/infra, applied/vertical, consumer, forward-deployed — because the bars differ more between families than between companies.
- Code each requirement with rules written in advance: gate (minimum-qualifications section, repeated, tied to the actual work), signal (preferred section, or template boilerplate every PM posting at that company carries), passing mention (named once, asked of the team not the PM). The counted census of 33 frontier-lab PM postings is the calibration example: technical depth 24/33 and evals 14/33, but building prototypes yourself 3/33 and SQL/Python 0/33 — coding rules and denominators turn a vibe into a statement that can be wrong in a useful way.
- Decode the core/model posting: gates are model-behaviour fluency, eval design and launch criteria, and working with researchers; prototyping is a differentiator, Python/SQL are not named. The winning artefact is an eval story — golden set, failure taxonomy, a launch/no-launch call with thresholds — not a demo app.
- Decode the platform/API posting: gates are API/tool-use design, golden datasets and judge calibration, task-completion measurement, and latency/cost trade-offs owned as product decisions. The winning artefact is a spec-plus-eval package: tool and permission design, judge agreement against human labels, a model-migration regression table.
- Decode the forward-deployed posting: Python/SQL, notebook prompt-chain tuning and regression gates are named because the PM sits inside customer deployments and debugs live systems. Here hands-on code is a gate, and the winning artefact is a shipped, guarded build — validation, read-only access, cost/latency numbers, failure log. Preparing this artefact for the lab role, or the eval story alone for this role, misallocates the same effort.
- Detect wish-list inflation explicitly: requirements that contradict the stated level (2+ years plus principal scope), laundry lists no single hire satisfies, and boilerplate copied across unrelated roles. Discount those lines rather than preparing against them, and say which lines you discounted and why — interviewers reward the discrimination, not blind compliance with the text.
- Convert the decode into a decision: which family you are actually qualified for now, which gaps are learn-now vs prove-with-artefact vs awareness-only, and a refresh cadence, because postings close and templates get rewritten. End by stating what evidence would change your read — a larger sample, a template change, a hiring-manager conversation — so the analysis stays falsifiable.

## Diagram

```text
Frame (titles, types, level, dates) -> stratify by family -> code gate/signal/boilerplate
   core: evals+researchers | platform: tools/judges | fwd-deployed: Python/SQL gates
        -> x/N per stratum -> artefact per family -> learn/prove/ignore decision
```

## Worked example

Hypothetical numbers, labelled as such: a candidate codes 30 postings, 10 per family. Python/SQL named as a gate in 0/10 core, 1/10 platform, 8/10 forward-deployed; eval ownership a gate in 9/10, 9/10 and 7/10; independent prototyping in 2/10, 5/10 and 9/10. Pooled, 'Python/SQL in 30% of AI PM jobs' is arithmetically true and decisionally useless; stratified, it tells the candidate exactly where to spend the next month. Numbers invented; stratify-before-counting is the lesson. The 24/33, 14/33, 3/33 and 0/33 census counts are from the EquationX study as reported in the sweep dossier.

## Alternates

- **Prepare one strong generalist portfolio for all three.** Wins when time is scarce and the artefact genuinely spans evals, prototyping and economics; loses when a family gate (named Python/SQL, judge calibration) is simply absent from it — generalist proof does not clear a specific gate.
- **Trust the largest creator sample instead of coding your own.** Wins as a prior for which families exist; loses as preparation evidence — samples are author-claimed, undated or unstratified, and your target family may be a small slice of their pool.

## Traps

- Quoting a pooled percentage across role families as if it described your target role.
- Treating preferred-section and boilerplate lines as gates, then preparing against a wish-list.
- Citing a creator's sample size or percentages as verified fact instead of author claim.
- Preparing a demo app for a core/model role whose gate is eval ownership and launch judgment.
- Reading one posting as company policy; templates and teams differ inside the same company.

## Follow-ups

**1. The posting asks for 8+ years and principal scope but is titled PM II. What do you do?** Flag level contradiction as wish-list evidence: discount the inflated lines, prepare against the level-consistent gates, and ask the recruiter which scope the hire will actually own.
**2. How many postings do you need before a percentage means anything?** Enough per stratum that one repost cannot swing it — report x/N with the stratum, date and title variants, and treat small-N percentages as directional, never precise.
**3. A creator says 80% of AI PM roles are applied, not core. Use it?** As a labelled author-claimed prior for where volume sits, not as your preparation denominator; verify against your own coded sample for your target segment.
**4. Where does 'hands-on' hide when code is not named?** In artefact language: working prototypes, AI-tool-built product artifacts as a minimum qualification, eval ownership. Code the artefact demanded, not just the tool named.
**5. The same company posts two PM roles with opposite bars. Which is real?** Both: family and team set the bar, not the logo. Stratify by role family first, company second.
**6. How do you keep the analysis current?** Date-stamp the sample, re-code on a cadence, and watch template changes — a rewritten company template is a stronger signal than one team's posting.

## Rubric (/100)

- Sampling frame, denominators, stratify-before-counting: 25
- Gate/signal/boilerplate coding with written rules: 20
- Per-family decode and matching proof artefacts: 25
- Wish-list detection and discounted lines named: 15
- Decision conversion: qualified-for, gaps, refresh, falsifiability: 15

## Closing answer

Job descriptions are data, and like any data they mislead when pooled. My first move is to stratify by role family — core, platform, applied, consumer, forward-deployed — because the bar differs more between families than between companies, and to code every requirement as gate, signal or boilerplate with rules written before counting. That is how a counted census can show evals in 14 of 33 lab postings and Python/SQL in none, while a forward-deployed posting names both as gates: both facts are true, for different jobs. Then I match proof to family — an eval-and-launch story for core, a spec-plus-judge package for platform, a guarded shipped build for forward-deployed — discount wish-list lines that contradict the level, and state what evidence would change my read.

## Sources

- Seed post, Diana Mag-Jean, 2026-12-24 — https://lnkd.in/p/d5XvhYWV (author sample, no N; author-claimed/unverified)
- EquationX Learn, counted census of 33 lab PM postings, 2026-11-10 — https://learn.equationx.ai/guides/ai-lab-pm-skills

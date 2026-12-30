---
title: 'Define success for a feature that will not move the North Star: choose between HEART, Goals–Signals–Metrics, funnel and AARRR framing and defend the guardrails'
group: Product Manager
order: 315
---
# Define success for a feature that will not move the North Star: choose between HEART, Goals–Signals–Metrics, funnel and AARRR framing and defend the guardrails

> Category: Metrics / framework selection · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: the seed post that triggered this question (Malay Krishna, 2026-12-29) lists six frameworks in an image that was not text-verifiable and is not reconstructed here; its course promotion is ignored. HEART/GSM definitions follow the Rodden et al. primary source; LinkedIn framework lists are author claims, not norms. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

You are launching a feature that, by your own estimate, cannot move the company North Star detectably. Leadership still asks: "How will we know it worked?" Choose between HEART, Goals–Signals–Metrics, funnel and AARRR framing — or combine them — define success, and defend your guardrails against a sceptical reviewer who wants a single number.

## Angle

Framework choice follows decision level: North Star judges the system, HEART×GSM judges whether this feature helped its users, funnel/AARRR localises leakage — so bound the North Star claim arithmetically, select HEART categories with reasons, build each through Goals–Signals–Metrics, and give guardrails veto power.

## Model solution — key points

- Open with the detectability bound, because it reframes the whole question. A feature can only move the North Star through the share of North Star events it touches; if that share is small, even a large relative improvement on those events produces a company-level effect below week-to-week noise. State the bound before launch. This is not lowering the bar — it is refusing to judge a feature by an instrument that cannot see it, which otherwise forces either credit-claiming on noise or declaring measurable work unmeasurable. The North Star still matters as context and as a guardrail against local optimisation harming the system, but it cannot be the primary success metric for this launch. Reviewers respect arithmetic; they rightly distrust post-hoc explanations for why the big number did not move.

- Choose HEART×GSM as the primary frame and say why the alternatives are secondary. HEART — Happiness, Engagement, Adoption, Retention, Task success — is Google's user-centred framework (Rodden, Hutchinson & Fu, CHI 2010) for exactly this grain of decision: did this capability help the users it touched? Goals–Signals–Metrics is its construction process: per selected category, state the goal, identify observable signals, then define metrics, in that order, so the outcome is named before the number. Funnel and AARRR (Acquisition, Activation, Retention, Referral, Revenue) framing answers a different question — where users leak between stages — and is the right diagnostic if adoption stalls, but it cannot measure within-stage task quality: conversion through a step can look healthy while users hate the step and make errors in it. AARRR also forces stages (referral, revenue) that may not exist at feature level. So: HEART×GSM primary, funnel as the adoption diagnostic, North Star as system context and guardrail. Naming what each framework is *for* is the selection defence.

- Select HEART categories, do not recite all five. The primary paper explicitly says not every category is appropriate for every product; skipping with stated reasons is method, not omission. For a typical utility feature: Task success is primary (completion rate, time on task, error and retry rates — effectiveness and efficiency on a defined task); Adoption measures whether eligible users discover and try it; Retention applies if the feature is meant to be used repeatedly, and exposes novelty spikes; Happiness is attitudinal survey data — valuable for trust and perceived quality, but lagging, sample-biased, and only quotable with response rate and sample definition attached; Engagement (frequency, depth, duration among users) is included only when more use genuinely means more value, and excluded — explicitly — for efficiency features where success means finishing sooner. Forcing all five produces noise dashboards and cherry-picking; selecting two or three with pre-registered primacy produces a decision.

- Build each selected category through GSM in public. Example shape: Task success — goal, users complete the task correctly without help; signals, completion, retries, support contacts; metrics, completion rate per attempt, median time to completion, tickets per 1,000 attempts. Adoption — goal, eligible users discover the feature; signal, first use; metric, share of eligible accounts active within a defined window. Happiness — goal, users trust the outcome; signal, post-task survey; metric, positive rate with response rate beside it. Writing goals first is the audit that kills vanity metrics: any proposed number that cannot complete a goal sentence is decoration, however well instrumented. This is also where leading versus lagging is settled — task success and adoption lead, retention and happiness lag, and the readout schedule should say when each will be judged instead of demanding all answers at week one.

- Defend guardrails as vetoes, not footnotes. HEART has no revenue, cost, trust or safety category, so a HEART win can hide exported damage: higher error severity, support cost, latency, notification fatigue, opt-outs, adjacent-cohort churn, infrastructure cost per successful task, or a regulated/trust metric the surface touches. Choose guardrails from the damage this feature could plausibly do, pre-register thresholds, and state the rule plainly: primary-metric win plus guardrail breach equals redesign, not ship. Against the reviewer who wants a single number, the answer is that a single number is exactly how local wins export global damage — the primary metric decides direction, guardrails decide permission. Also guard the measurement itself: segment by cohort and surface so aggregate means do not hide a failing slice, and report survey lag rather than presenting early attitudinal data as settled.

- Close with the decision rule and readout plan. Pre-register: primary metric and the bar that counts as success, guardrail thresholds, the minimum observation window per category (task success early, retention and happiness later), what happens on each outcome — ship, iterate, roll back — and what evidence would change the framework choice itself, for example funnel diagnosis if adoption fails while task success among triers is strong. Success defined this way is falsifiable before launch, which is the difference between a metrics framework and a metrics story told afterwards.

$$ \text{max North Star lift} \;\le\; \text{touch share of North Star events} \times \text{relative improvement} \qquad \text{task success rate} = \frac{\text{completed without error or help}}{\text{attempted}} $$

## Diagram

```text
Decision level -> framework
company system      -> North Star + input tree (context + guardrail here)
this feature        -> HEART x GSM, categories selected with reasons
adoption stalls?    -> funnel / AARRR diagnostic (where, not how well)

HEART: Happiness (survey: lag + bias) · Engagement (only if more = better)
       Adoption · Retention (novelty check) · Task success (usually primary)
GSM per category: Goal -> Signals -> Metrics
Guardrails (veto): errors, cost/task, latency, trust, opt-outs, churn
Rule: primary win + guardrail breach = redesign, not ship
```

## Worked example

Hypothetical worked example (illustrative numbers only): the feature is one-click export replacing a five-step wizard; North Star is weekly reports shared; exports touch a hypothetical 4% of sharing events, so a 25% relative improvement bounds North Star lift near 1%, inside noise — stated up front. Selected HEART categories: Task success primary, Adoption, Happiness; Engagement skipped because faster is the point, Retention skipped because export is episodic. GSM metrics: completion rate per attempt and median time to file; share of eligible accounts using one-click export within 28 days; post-export "met my need" rate with response rate. Guardrails: malformed-file rate, export tickets per 1,000 exports, p95 latency, cost per successful export, overall retention. Hypothetical four-week readout: completion 71% to 93%, median time 4.1 to 0.6 minutes, adoption 38% of eligible accounts, happiness 87% positive on 6% response (directional only), guardrails flat except cost per export up 12% within tolerance, North Star up 0.3% and correctly ignored as undetectable-by-design. If adoption had stalled at 5% while task success among triers was 95%, the funnel diagnostic would take over to find the discoverability leak — framework hand-off, not framework failure. Numbers invented; the transferable defence is the bound, the selection with reasons, GSM construction, and guardrails with veto power.

## Alternates

- **North Star as primary anyway, for leadership simplicity** — Wins only if the feature's touch share is actually large enough to detect; otherwise it manufactures noise-chasing and false failure or false credit.
- **Funnel/AARRR as the primary frame** — Wins if the open question is genuinely stage leakage in a growth motion; loses for task-quality features, where healthy conversion hides errors, effort and dissatisfaction inside the step.
- **Single composite success score** — Wins for executive reporting brevity; loses as a decision instrument, because weighting hides which category moved and lets a guardrail breach be averaged away.

## Traps

- Reciting HEART, AARRR and North Star definitions without choosing by decision level; framework recall is not framework selection.
- Forcing all five HEART categories onto the feature, then cherry-picking whichever moved; the primary source expects selection and skipping.
- Metric-first construction: starting from instrumented numbers and inventing goals afterwards, instead of Goals–Signals–Metrics in order.
- Quoting Happiness without response rate, sample or lag; attitudinal data is slow and self-selected by construction.
- Using Engagement for an efficiency feature, celebrating more time in a flow whose value is finishing sooner.
- Guardrails listed but never allowed to veto; a primary win that exports cost, errors or distrust is not a win.
- Demanding retention and happiness verdicts at week one, or judging task success only after a quarter; each category has its own clock.

## Follow-ups

**1. Leadership still wants one number. What do you give them?** One primary metric with its bar, plus guardrail status as pass/veto — a headline and a permission check. Refuse a composite that averages away a breach; offer the single number for reporting, not for the ship decision.

**2. When would AARRR be the right primary frame instead?** When the decision is growth-system diagnosis: acquisition quality, activation leakage, referral mechanics, revenue conversion across stages. If the question is where users drop between stages, funnel/AARRR leads and HEART explains the within-stage quality behind the drop.

**3. How do you handle Happiness measurement honestly?** In-product, post-task, sampled consistently; report response rate, sample definition and collection lag beside every score; treat early reads as directional; never compare scores across different sampling frames. If response is too biased to use, say so and lean on behavioural signals.

**4. Task success is up, adoption is flat. Success or failure?** A discoverability failure, not a feature failure: the funnel diagnostic localises where eligible users drop before first use, and the fix is entry points, onboarding or targeting — judged by adoption movement with task success held as guardrail.

**5. What if the feature later scales and starts touching the North Star?** Promote the frame: as touch share grows, North Star and its input tree become detectable and should join as primary evidence, with HEART retained to explain *why* the system metric moved. Framework choice follows decision level and detectability, both of which can change.

**6. How is this different from just picking good metrics without a framework?** GSM forces goal-before-metric discipline and HEART forces category selection with reasons, including what you deliberately skip. Without the structure, teams instrument what is easy, skip attitudinal and retention clocks, and discover guardrail damage after launch. The framework is starting structure that makes the judgement faster and auditable — not a substitute for it.

## Rubric (/100)

| Dimension | Points | What earns them |
|---|---:|---|
| Framing / detectability | 20 | Bounds North Star effect arithmetically; chooses framework by decision level |
| HEART selection | 20 | Selects/skips categories with reasons; knows Happiness lag/bias and Engagement limits |
| GSM construction | 20 | Goal→Signals→Metrics per category; leading vs lagging clocks stated |
| Guardrails | 20 | Damage-derived guardrails with pre-registered thresholds and veto rule |
| Decision rule | 20 | Falsifiable success bar, readout windows, ship/iterate/rollback outcomes, framework hand-off |

## Closing

I would not judge this feature by the North Star, and I would show the arithmetic for why: its touch share bounds the possible company-level effect below noise, so the North Star becomes context and guardrail, not primary evidence. The primary frame is HEART built through Goals–Signals–Metrics, with categories selected and skipped for stated reasons — task success usually primary, adoption and retention on their own clocks, happiness reported with its lag and response bias, engagement only where more use truly means more value. Funnel and AARRR stay ready as the diagnostic if adoption stalls, because they localise leakage but cannot measure task quality. Guardrails chosen from the damage the feature could export carry veto power, so a primary-metric win that breaches cost, error or trust thresholds is a redesign brief, not a launch. Success is pre-registered and falsifiable; the framework supplied the structure, and the selection, bounds and veto rules are the judgement.

## Sources

- Malay Krishna, 2026-12-29, https://lnkd.in/p/ddwqPRnn — seed trigger only: frameworks as starting structure, not the answer; six frameworks image-only, not reconstructed; course promotion ignored.
- Primary: Rodden, Hutchinson & Fu (Google), "Measuring the User Experience on a Large Scale: User-Centered Metrics for Web Applications", CHI 2010, https://research.google/pubs/measuring-the-user-experience-on-a-large-scale-user-centered-metrics-for-web-applications/ — HEART categories, Goals–Signals–Metrics, not every category always appropriate.
- Primary (vendor, framework as operating model): Amplitude, *The North Star Playbook* (Cutler & Scherschligt, 2019), https://amplitude.com/blog/introducing-north-star-playbook — North Star scoped to customer value leading revenue; not a roadmap or prioritisation method; term predates Amplitude, attribution contested.
- Creator evidence, author claims unverified: Sidhant Sushil on CIRCLES/RICE/HEART in real teams, https://www.linkedin.com/posts/sidhantsushil_productmanagement-metrics-productthinking-activity-7424416367652691968-laNa ; Himanshu Tripathi (slug-derived) on North Star misuse, https://www.linkedin.com/posts/himanshu-tripathi1011_productmanagement-productthinking-metrics-activity-7462434421552361473-55KZ ; Halima Benali on North Star as customer business outcome (results author-claimed), https://www.linkedin.com/posts/halima-benali_why-your-north-star-metric-shouldnt-be-activity-7437094213399269376-OUiK .

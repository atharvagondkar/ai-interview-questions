---
title: Sensor data: predict equipment failure
group: Forward Deployed Engineering
order: 101
---
# Sensor data: predict equipment failure

> Category: Decomposition / data · Difficulty: hard · Company: Palantir · Status: unverified claim · Sourcename: Open-FDE — FDE interview question bank

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Terabytes of sensor data from industrial equipment; warn before failures. Design ingestion, features, alerting.

## Solution

### Points

- Clarify: which failures, warning horizon, cost of false alarm vs missed failure, who acts on alerts.
- Ingestion: streaming + batch backfill, time alignment, sensor dropout/calibration handling, downsampling strategy.
- Model: anomaly detection + supervised on labelled failures; features from windows/FFT; evaluate precision at fixed alert budget.
- Product: alert triage UI with evidence, feedback labels from technicians, threshold tuning per asset class.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is labels are scarce; alert precision decides adoption.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Industrial sensors (terabytes) --> streaming ingestion
                                   + batch backfill
                        |
                        v
Time alignment; dropout/calibration handling; downsampling
                        |
                        v
Features from windows/FFT over labelled failure history
                        |
                        v
Model: anomaly detection + supervised failure prediction
evaluated as precision at a fixed alert budget
                        |
                        v
Alert triage UI with evidence --> technician feedback labels
thresholds tuned per asset class; horizon + costs explicit
```

## Deep dive — derivations, edge cases and decision rules

The governing derivation is Bayes' rule applied to a rare event, because it explains why a model that sounds excellent produces alerts technicians ignore. Let the base rate of failure within the warning horizon be $\pi$, sensitivity (recall) be $Se$, and false-positive rate be $FPR$. The probability an alert is real — precision, or positive predictive value — is:

$$\text{PPV} = \frac{Se\,\pi}{Se\,\pi + FPR\,(1-\pi)}$$

With $\pi=0.002$ per asset-week, $Se=0.9$ and $FPR=0.01$, precision is $0.0018/(0.0018+0.00998)\approx15\%$: five of six alerts are false, even though the model catches $90\%$ of failures and is "99% specific." This is why evaluation must be precision at a fixed alert budget (alerts per technician per week), not AUC, and why threshold choice is an economic decision: alert when predicted failure probability $p$ satisfies $p \times C_{\text{missed}} > (1-p) \times C_{\text{false alarm}}$, giving break-even $p^* = C_{\text{FA}}/(C_{\text{FA}}+C_{\text{missed}})$ after netting out planned-repair cost. Feature design follows physics, not fashion. Vibration spectra need sampling at least twice the highest fault frequency of interest (Nyquist), so downsampling for storage must happen after spectral features — band energies, harmonics of shaft speed, envelope peaks at bearing fault frequencies — are extracted at the edge; storing only hourly means destroys the signal that distinguishes a bearing defect from imbalance. Labels are the scarcest asset: failures are rare, maintenance logs record interventions rather than failure onsets, and assets repaired after an alert never reveal whether they would have failed (censoring). Treat "alert followed by confirmed defect on inspection" as the label, and keep a silent shadow period where alerts are logged but not shown, to estimate what would have happened.

**Hypothetical worked example (invented figures).** A plant has $2{,}000$ rotating assets; unplanned failure costs $\$48{,}000$ in downtime and secondary damage, a planned repair triggered by a true alert costs $\$9{,}000$, and a false-alarm inspection costs $\$650$ in labour and lost production. Net saving per true alert is $\$39{,}000$. Break-even alert probability: $p^* = 650/(650+39{,}000) \approx 1.6\%$ — economically, alerting is cheap relative to missing, so the threshold should be low. But the binding constraint is human: two technicians can action at most $30$ alerts per week. Suppose the model at $p>1.6\%$ fires $140$ alerts/week with precision $11\%$ (about $15$ true). Expected weekly value $=15\times39{,}000 - 125\times650 = 585{,}000-81{,}250=\$503{,}750$, yet the queue overflows and true alerts wait behind false ones. Raising the threshold to the top $30$ alerts/week, where precision is hypothetically $38\%$ (about $11$ true, $19$ false), yields $11\times39{,}000-19\times650=\$416{,}650$ per week and is actually operable. The sensitivity that matters: if inspection cost rises to $\$3{,}000$ (shutdown required), break-even $p^*$ rises to $7.1\%$ and the $140$-alert policy's value falls to $585{,}000-375{,}000=\$210{,}000$, below the capped policy — so the right threshold flips with inspection cost, not with model quality.

Probes: "Accuracy is 99.8%, ship it?" A never-alert model is $99.8\%$ accurate at this base rate; demand precision/recall at the operating threshold. "A sensor drifts and starts alerting constantly." Separate sensor-health monitoring (flatline, drift, dropout detectors) from asset-health alerts, and quarantine a channel rather than letting it poison features. "We replaced the fleet; performance collapsed." New asset classes need their own baselines and thresholds; pooled models hide per-class failure. "Can you predict remaining useful life in days?" Only with run-to-failure trajectories; otherwise give a risk score over a stated horizon and refuse false precision.

Decision rules: if alert volume exceeds technician capacity for two consecutive weeks, then raise the threshold to fit the budget even at lower recall, because an ignored queue has zero effective recall; if precision at the operating point falls below $10\%$ on confirmed-inspection labels, then pause alerting to that asset class and retrain or re-instrument; if a channel's dropout exceeds $5\%$ of samples in a day, then exclude it from features and flag data quality rather than imputing silently; if warning lead time is shorter than the time needed to schedule a planned repair, then the alert is operationally worthless — reframe the horizon or do not sell it as prevention.

### Sources

- NASA Ames Prognostics Center of Excellence, PCoE Datasets: https://www.nasa.gov/ames/intelligent-systems/pcoe/datasets/
- ISO 13374-1:2003, Condition monitoring and diagnostics of machines: https://www.ISO.org/standard/21832.html?browse=ics

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

labels are scarce; alert precision decides adoption

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around labels are scarce; alert precision decides adoption: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Clarify: which failures, warning horizon, cost of false alarm vs missed failure, who acts on alerts. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to labels are scarce; alert precision decides adoption; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Ingestion: streaming + batch backfill, time alignment, sensor dropout/calibration handling, downsampling strategy. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where labels are scarce; alert precision decides adoption needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Sensor data: predict equipment failure”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is labels are scarce; alert precision decides adoption. I would start by clarify: which failures, warning horizon, cost of false alarm vs missed failure, who acts on alerts. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)

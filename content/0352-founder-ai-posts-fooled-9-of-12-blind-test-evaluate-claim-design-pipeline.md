---
title: "A founder claims AI posts in creators' voices 'fooled him 9 times out of 12' in a blind test — evaluate the claim, then design the content pipeline you would actually ship"
group: Latest — Dec 2026 update
order: 352
---

# A founder claims AI posts in creators' voices 'fooled him 9 times out of 12' in a blind test — evaluate the claim, then design the content pipeline you would actually ship

> AI PM / evals · practice-style, company — · AI voice blind-test sweep 2027-01-01

## Definition

**Practice-style question (company —, not reported as asked anywhere). A
founder shows you his build-in-public experiment: he scraped up to ~200
posts each from 10 creators (5 X, 5 LinkedIn, via a free-tier aggregator
API), had an LLM write a per-person writing guide from 160 posts with 40
held out, generated versions of held-out posts from idea + facts + guide,
then blind-tested himself on 24 anonymised posts (12 AI, 12 real). He
caught only 3 of the 12 AI posts — "fooled 9 times out of 12" — iterated
on slop-flagging, and now wants to ship a phone app: note in, AI draft in
a creator's voice, approve/skip, scheduler publishes. (1) Evaluate the
claim: what does 9/12 actually establish? (2) Design the content pipeline
you would actually ship — including what you refuse to ship from his
version.**

> Evidence note: seed Veer Adyani, https://lnkd.in/p/d_gmMCUX (framing
> only, nothing copied, author claims unverified — corpus sizes, the 3/12
> catch rate and the scraping leg's legality are all author-reported).
> Verification dossier conclusions used here: the tooling is feasible;
> the inference "therefore indistinguishable" is not established; the
> scraping leg is the weakest (LinkedIn §8.2 / X terms prohibit scraping
> outside published interfaces, aggregators included on LinkedIn's
> reading); Buffer-style scheduling with genuine human approval is the
> strongest leg. Hypothetical numbers labelled. Cross-links: review queue
> 0211, golden set with held-out slice 0207, pairwise-vs-pointwise judge
> 0206, LLM-judge trust 0108, AI-only social network 0004; SD case 0542
> (approve-before-publish pipeline).

## Answer points

- **Restate the claim precisely before judging it.** "Fooled 9/12" =
  caught 3/12 AI posts = sensitivity (true-positive rate) of 25% for one
  rater on 12 items. It is *not* overall accuracy, *not* "indistinguishable
  from those creators", and *not* evidence the writing guide caused
  anything. A strong answer names the estimand the founder thinks he
  measured versus the one he actually measured.
- **The statistics cannot carry the headline.** Under random guessing
  ($p=0.5$), $P(X \le 3)$ for Binomial(12, 0.5) is 0.073 one-sided,
  two-sided $p \approx 0.146$ — not significant. The 95% Wilson interval
  for 3/12 is roughly **8.9%–53.2%**: it includes chance (50%) and
  genuinely poor detection, and n=12 cannot tell them apart. Power is
  low — even at true 75% sensitivity this design rejects chance only
  about 65% of the time. "Consistent with chance" is the correct verdict,
  and it matches the literature: a Georgetown/PNAS study (1,100+
  participants, 19,500 paired comparisons) found 58.6% correct overall
  and X posts at chance; the TURING study found ~59% human accuracy with
  a bias toward labelling text "human". Humans missing most AI text is
  the *expected* outcome with no voice cloning at all.
- **The missing false positives make accuracy unknowable.** With TP=3,
  FN=9 and unknown FP among the 12 real posts: FP=0 → 62.5% accuracy;
  FP=3 → 50%; FP=6 → 37.5%; FP=9 → 25%. If he was conservative about
  calling anything AI, 3/12 mostly measures his threshold (the known
  human bias toward "human"), not clone quality. No confusion matrix,
  no claim. Demand sensitivity, specificity, precision and confidence
  ratings, per voice — pooling 10 voices into 24 posts hides whether it
  worked for two voices and failed for eight.
- **Design flaws stack in the founder's favour.** Sole rater is the system
  builder (not independent, knows the tells he iterated against —
  iterating slop-flags then re-testing on the same distribution is
  training on the test). Selection of "some of the 40" holdout undisclosed
  (random? best generations? most generic real posts?). Announced 50%
  base rate, nothing like a real feed, so detection behaviour doesn't
  transfer. Idea + facts handed to the rewriter removes the hardest part
  of authorship — having the idea and choosing what to omit — and tests
  only surface rendering of content-matched rewrites. No baseline: no
  no-guide or wrong-guide control, so nothing attributes any effect to
  the per-person guide versus the model being good at platform pastiche
  by default. Holdout leakage unaddressed (near-duplicate series posts
  across the split; public posts possibly in model pretraining — "fresh
  agent" controls conversation memory, not model memory).
- **Detectors and stylometry don't rescue the claim either way.** AI
  detectors score statistical patterns, not authorship; Liang et al.
  found seven GPT detectors flagging non-native English essays as AI at
  a 61.22% average false-positive rate, and simple prompting bypasses
  them. Short social posts carry sparse stylistic signal — function-word
  frequencies are high-variance, topic noise dominates — so fooling a
  human reader of short posts is far easier than passing stylometric
  verification, and a 160-post mixed-platform corpus is a thin basis for
  a stable "voice fingerprint". Tells-lists ("25 AI writing tells") are
  contested folklore against chance-level measured detection; present
  detection as contested, not settled.
- **Separate the three acts the seed merges.** (a) Drafting in your *own*
  voice from your own notes with human approval — ghostwriting with a
  tool; duties are truth of claims and editorial responsibility.
  (b) Studying public creators' style to learn — ordinary research;
  bulk automated copying to build the corpus is where platform terms
  bite. (c) Publishing text designed to pass as a specific other person
  without consent/disclosure — impersonation-adjacent, trades on their
  identity, and optimising for "even I can't tell it from them" is
  optimising for the exact property disclosure rules exist to counteract.
  Ship (a), learn from (b) manually/officially, refuse (c) as a feature.
- **The pipeline you would ship.** Note capture → draft in the owner's
  voice from a versioned guide built on their own exported/consented
  corpus → review UI showing exact text + diff + provenance (model,
  guide version) → approve/skip/edit where approval binds to the content
  hash (any edit = new version = new approval; approvals expire) →
  scheduler/outbox → idempotent publish via official API or scheduler
  (unique idempotency key per approved slot, lease, reconcile-before-
  retry on ambiguous timeout, per-channel rate budget, token lifecycle)
  → provider post ID + label receipt in an append-only audit log.
  AI-label propagation: disclosure metadata inside the approval hash;
  set the native flag where the channel supports it (Buffer passes an
  AI-generated flag to X original posts, Instagram, TikTok video,
  YouTube Shorts — **not** LinkedIn text), in-text disclosure fallback
  decided before approval where it doesn't, fail closed where policy
  requires a label no channel form can carry. EU AI Act Article 50
  (applicable since 2 Aug 2026) exempts public-interest AI text under
  genuine human editorial review — which version-bound approval
  evidences and a rubber stamp does not; log approver, time-on-review
  and edit distance. No automated engagement; no scraping leg —
  aggregator access does not cure platform terms, and the aggregator's
  own terms push upstream compliance onto the user.
- **Prove it properly, then measure the gate.** Credible eval:
  pre-registered random sample, 100+ items per condition, multiple
  independent raters who don't know the method, novel ideas (not
  holdout rewrites), no-guide control, full confusion matrix with
  confidence, per-voice results, detector/stylometry as secondary
  signal only. Product metrics after ship: approval edit-distance
  distribution, time-on-review, skip/expiry rates (rubber-stamp alarms),
  duplicate-publish rate (target zero), label-receipt coverage,
  retraction rate. The interesting claim — guide beats no-guide, in
  voice, on novel ideas, to independent readers — is testable; the
  founder just hasn't tested it yet.

## Worked maths (hypothetical where labelled)

Sensitivity $= 3/12 = 25\%$. Chance test: $X \sim \text{Binomial}(12, 0.5)$,
$P(X \le 3) = 0.073$, two-sided $\approx 0.146$. Wilson 95% interval
$\approx [8.9\%,\, 53.2\%]$; exact Clopper–Pearson $\approx [5.5\%,\, 57.2\%]$.
Accuracy depends on unreported FP: $(3 + (12-\text{FP}))/24$ — 62.5% at
FP=0 down to 25% at FP=9. To distinguish 60% true detection from 50%
chance at 80% power (one-sided, $\alpha=0.05$) needs on the order of
150+ judged AI items per condition — labelled approximation, but it shows
why 12 items was never going to settle anything. Corpus maths cuts the
other way: 160 posts/person even at 300 words each is ~64k tokens, well
inside a 200k-token context window, so guide-building feasibility was
never the question; validity is.

## Decision table

| Founder's leg | Verdict | Why |
|---|---|---|
| Phone note → AI draft → approve/skip → scheduler | **Ship** | Official-API publishing with genuine human approval is the legitimate core |
| Voice guide from owner's own corpus | **Ship** | Own data, own voice, versioned guide, provenance at review |
| Scraped creator corpus via aggregator | **Refuse** | LinkedIn §8.2 / X terms; aggregator terms push compliance to user |
| Publish in named creators' voices | **Refuse** | Impersonation-adjacent without consent/disclosure |
| "Fooled 9/12" as marketing proof | **Refuse** | Chance-compatible, FP missing, self-rated, no baseline |
| Blind test as internal eval | **Rebuild** | Pre-register, independent raters, novel ideas, no-guide control, confusion matrix |

## Follow-ups

- Founder says "but users will love posting as their favourite creator" —
  pointer: that is the impersonation feature; offer own-voice quality and
  style *learning* (structure/hooks) instead, consent-based creator
  partnerships if named voices are ever involved.
- What if false positives were zero — claim saved? — pointer: accuracy
  62.5% with sensitivity 25% means a conservative threshold, still
  chance-compatible on the AI items, still self-rated with no baseline;
  better, not proof.
- How many raters/items for a credible rerun? — pointer: 100+ items per
  condition, multiple independent raters, pre-registered sampling,
  report inter-rater agreement; power the effect you claim.
- Detector says the drafts are 98% human — ship? — pointer: detectors
  measure statistical pattern, are biased against non-native writers
  (Liang et al. 61.22% FP) and are bypassable; secondary signal only,
  never an authorship gate.
- Approval becomes a rubber stamp at scale — pointer: one-at-a-time
  exact-text review, hash-bound approval with TTL, edit-distance /
  time-on-review alarms, no bulk approve (see 0211).
- LinkedIn post needs a label but the scheduler can't pass one —
  pointer: in-text disclosure decided pre-approval, or fail closed;
  never silently unlabelled (Buffer flag unsupported for LinkedIn text).
- Guide quality drifts after a model upgrade — pointer: pin model +
  guide version per draft, provenance in review UI, regression blind
  set rerun before rollout, rollback to prior guide version.

## Alternates

- **Scheduler-native approval only** (no custom pipeline): right for a
  solo creator if the plan's approval workflow is real — but check plan
  gating (Buffer require-approval is Team-plan) and you lose hash-bound
  approval, label receipts and audit.
- **Human ghostwriter + AI research assistant**: AI gathers sources and
  outlines, human writes; strongest authenticity story, weakest scale —
  correct when voice *is* the brand.
- **Consent-based creator voice licensing**: creators opt in, are paid,
  posts labelled as licensed/AI-assisted; turns the refused feature into
  a partnership product — only with explicit consent and disclosure.

## Traps

- Accepting 9/12 as "75% indistinguishable" without asking for false
  positives, base rate or who rated.
- Treating sensitivity as accuracy, or a self-test as independent
  evaluation.
- Attributing the result to the writing guide with no no-guide control.
- Iterating against the test set, then re-testing on it.
- Recommending an AI detector as an authorship or quality gate.
- Shipping the scraping leg because an aggregator API makes it easy —
  convenience is not authorisation.
- Publishing in another person's voice and calling a label a cure for
  impersonation.
- Approve button that approves a row, not the exact text — regeneration
  after approval publishes unreviewed content.

## Deployment — AWS / GCP / Azure

Capture/review API: API Gateway + Lambda/ECS (AWS), Cloud Run (GCP),
Container Apps (Azure). Drafting: Bedrock / Vertex AI / Azure OpenAI.
Versioned draft store: DynamoDB or RDS / Firestore or Cloud SQL / Cosmos
DB or Azure SQL. Scheduler + outbox: EventBridge + SQS / Cloud Scheduler
+ Cloud Tasks / Service Bus + timer. Publisher worker with lease and
idempotency-key unique constraint; OAuth tokens in Secrets Manager /
Secret Manager / Key Vault; audit log to immutable object storage.
No managed service provides hash-bound approval or cross-provider
idempotent social publishing — that logic is yours on every cloud;
verify names/tiers/regions.

## Rubric (/100)

Claim restated as sensitivity with missing FP named (15) · statistics:
binomial/Wilson, chance-compatibility, power (20) · design flaws:
self-rater, selection, base rate, idea+facts, no baseline, leakage (20) ·
detector/stylometry honesty (10) · three-acts separation and refusals:
scraping, impersonation, marketing claim (15) · shippable pipeline:
hash-bound approval, idempotent publish, label propagation, audit (15) ·
credible re-eval + gate metrics (5).

## Spoken closing

"Nine out of twelve sounds like a result until you ask what was actually
measured: one builder rating his own system, twelve items, no false
positives reported, no baseline — a number the literature predicts for
almost any AI text. I'd ship the honest core of his idea — your notes,
your voice, your approval of the exact text, idempotent scheduled
publishing with labels that actually propagate — and refuse the scraped
corpus, the borrowed identities and the marketing claim. Then I'd run
the blind test properly, because the interesting question is still open."

## Primary sources

- Seed (framing only, claims unverified): Veer Adyani,
  https://lnkd.in/p/d_gmMCUX
- Georgetown / PNAS blind-test report (58.6% correct, X at chance):
  https://mccourt.georgetown.edu/news/mccourt-faculty-find-people-struggle-to-tell-ai-from-human-political-posts/
- Liang et al., detector bias against non-native writers:
  https://arxiv.org/abs/2304.02819v1
- LinkedIn prohibited software / §8.2:
  https://www.linkedin.cn/help/learning/answer/a1341387
- Buffer AI-generated flag by network:
  https://support.buffer.com/articles/flagging-posts-as-ai-generated-in-buffer-V7jAnzYJ5n
- EU AI Act Article 50: https://www.aigolex.com/ai-act/en/article/50

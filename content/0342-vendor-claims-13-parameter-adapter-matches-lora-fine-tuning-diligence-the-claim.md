---
title: 'Vendor claims a 13-parameter adapter matches LoRA fine-tuning — diligence the claim before you ship it (AI engineering)'
group: Latest — Dec 2026 update
order: 342
---

# Vendor claims a 13-parameter adapter matches LoRA fine-tuning — diligence the claim before you ship it (AI engineering)

> Category: AI engineering / PEFT · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material, and not a reported interview question. Curated-topic provenance only: Lan Chu's LoRA-variants post (2026-12-30, https://lnkd.in/p/dyZ-yg8V), whose "fine-tune a 7B model by updating only 13 numbers" hook is the trigger; no seed wording, diagrams or claims are reused, and author claims are unverified. Technical facts below are from the primary papers linked in Sources, checked 2026-12-31. All vendor/scenario details are labelled hypotheticals.

## Prompt

Hypothetical scenario: a vendor is pitching your team an adapter product built on TinyLoRA-class tiny updates. Their deck says: "Fine-tune a 7B model by updating only 13 numbers. Matches full fine-tuning quality at a millionth of the adapter size. Drop-in replacement for your LoRA SFT pipeline for per-tenant customisation." Your current system SFTs per-tenant LoRA adapters (rank 16, all linear modules) on an open-weight base to teach tenant terminology, support policy and escalation behaviour. Leadership wants to know whether to pilot the vendor. You are the AI engineer asked to diligence the claim and give a ship / no-ship recommendation. Address: what the underlying research result actually is; the exact questions and measurements that separate a real elicitation win from a category error; the parameter-count and cost maths you would check yourself; the evaluation you would run before any pilot; and what you would pilot instead if the claim collapses. A companion question, [choose a LoRA variant under memory, activation and quality constraints](0343-choose-lora-variant-under-memory-activation-quality-constraints-qlora-lora-fa-vera-dora-tinylora.html), covers variant selection once diligence is done; LoRA/QLoRA basics are in [LoRA and QLoRA: how low-rank fine-tuning works](0160-lora-and-qlora-how-low-rank-fine-tuning-works-and-when-it-beats-full-fine-tuning.html) and are assumed.

## Angle

The scored core is claim decomposition under social proof. The 13-parameter result is real research with a precise scope — GRPO reinforcement learning with verifiable reward, on math, on a base model already at 76%, recovering most but not all of the full-fine-tuning gain — and the vendor deck has stripped every qualifier that makes it true. Strong candidates reconstruct the original result exactly (signal, base score, full-FT score, SFT control, tying), notice the workload mismatch (RL elicitation versus SFT knowledge/behaviour teaching), do whole-model parameter maths instead of accepting per-matrix numbers, and design a falsifying evaluation on their own task with pre-agreed kill criteria. Candidates who either dismiss tiny updates as impossible (they are not — the elicitation finding is genuine) or accept "matches fine-tuning" at face value both fail: the senior answer is that the claim is true in a regime the buyer does not operate in, and valuable in a narrower regime the buyer might.

## Definitions first

- **TinyLoRA mechanism.** Builds on LoRA-XS: per adapted module, take the truncated SVD of the frozen weight $W$ ($U, \Sigma, V$ frozen, main setting $r=2$), and parameterise the core matrix as $R = \sum_{i=1}^{u} v_i P_i$ with $P_i$ fixed random matrices and $v \in \mathbb{R}^u$ trainable, so $W' = W + U\Sigma(\sum_i v_i P_i)V^\top$. With $v$ **tied/shared across every adapted module in the whole model** and $u=13$, total trainable parameters = 13 (26 bytes in bf16). Untied, the same $u$ on a 196-module model is 2,548. Per-module updates still differ via each module's own SVD basis and random projections.
- **The exact result.** Morris et al. (FAIR at Meta/Cornell/CMU), "Learning to Reason in 13 Parameters", arXiv:2602.04118: GRPO RL with exact-match reward on GSM8K, Qwen2.5-7B-Instruct, base 76% → **91% at 13 parameters**, 95% at 120 parameters, ~95% full fine-tuning. Thirteen parameters recover ~79% of the base→full-FT gain; "within 5% of full fine-tuning" is 91 versus ~95 percentage points. Harder-math average: base 40.3 → 50.1 at 13 → 53.2 at 196 → 55.2 full FT (~66% gain retention at 13), with base/full-FT rows imported from SimpleRL under a different protocol.
- **The SFT control — the number that kills the deck.** Same setup, supervised fine-tuning: **83% at 13 parameters, 84% at 120**. SFT needs roughly 100–1000× larger updates to match RL. Authors' hypothesis: RL reward is sparse/clean (few bits per prompt); SFT must absorb token-level detail including noise. Authors limit claims to math/verifiable-reward reasoning and large models; generalisation elsewhere is explicitly unknown.
- **Elicitation vs knowledge injection.** Base at 76% GSM8K already has the capability; tiny RL updates steer style, output length and already-present reasoning. There is no evidence 13 parameters teach a genuinely new skill, domain or tenant policy. Your per-tenant SFT workload — terminology, policy, escalation behaviour — is knowledge/behaviour teaching, the opposite regime.
- **Confounds and protocol details.** Learning rate swept per update size (7 values, best-of, 3 seeds averaged); Qwen-family models ~10× more parameter-efficient than LLaMA at tiny sizes (LLaMA barely improves below 5 parameters); possible Qwen pretraining exposure to similar examples flagged by the authors; larger backbones need fewer parameters (Qwen3-8B 94.7% GSM8K at 13). "13 numbers" is trainable-parameter count, not training compute — RL rollouts cost full generation compute.

$$ \text{base } 76\% \;\xrightarrow{\text{GRPO, } u=13}\; 91\% \;\xrightarrow{\text{full FT}}\; {\sim}95\% \qquad \text{SFT, } u=13:\; 83\% $$

## Model solution — key points

- **Reconstruct before you rebut.** Open with the exact result above, credited as genuine: low-dimensional RL elicitation is a real finding. This establishes that your objection is scope, not scepticism about the research — and forces the vendor to defend the transfer to SFT per-tenant teaching, which is where their claim lives.
- **Name the three stripped qualifiers.** (1) Signal: GRPO/verifiable reward, not SFT — and the paper's own SFT control (83%) is the direct evidence against "drop-in replacement for your LoRA SFT pipeline". (2) Base capability: 76% pre-training means elicitation headroom; ask what the vendor's base scores on *your* tenant tasks before adaptation. (3) Task family: exact-match math on a large Qwen-family model; authors disclaim generalisation, and LLaMA-family/smaller models behave far worse at tiny sizes. Any one qualifier breaks the deck; together they invert the recommendation.
- **Do the count maths yourself, whole-model.** Per-matrix numbers (the viral worked example: one 6,144×2,048 Qwen3-1.7B MLP matrix, LoRA r=16 = 131,072) are not system numbers. All-linear r=16 on Qwen3-1.7B (28 layers × 7 modules = 196): LoRA 17,432,576 trainable (≈34.9 MB bf16 per tenant), VeRA 576,576 (≈1.15 MB), LoRA-XS r=16 50,176, TinyLoRA 13 tied / 2,548 untied. Then ask what the saving buys: adapter storage and optimiser state collapse, but training compute (RL rollouts or SFT steps), data curation, per-tenant evaluation, serving residency and base-upgrade re-validation do not. If storage was never your binding cost, a million-fold smaller adapter saves approximately nothing.
- **Interrogate the vendor's evidence, specifically.** Which base model and size? Which modules adapted, tied or untied, what $u$ and $r$? RL or SFT, what reward/verifier? Base, tiny-adapter, LoRA and full-FT scores on the same protocol, same eval, how many seeds, LR sweep budget? Any tenant-like SFT task at all, or only verifiable-reward benchmarks? Serving form: merged, runtime-supported adapter, or reconstruction from seed/config — and who archives that recipe? Deletion story per tenant? Base-upgrade story? Refusal or vagueness on the SFT control question is itself the answer.
- **Design the falsifying evaluation before any pilot.** Pre-register: representative tenants (including a regulated/hard one), your existing per-tenant golden sets (terminology accuracy, policy compliance, forbidden commitments, escalation correctness), arms = base / current LoRA SFT / vendor tiny adapter / (if feasible) full FT ceiling, identical data budgets, multiple seeds, pre-agreed non-inferiority margin and kill criteria. Include an elicitation sub-task where the vendor might legitimately win (format compliance, schema-valid output, tool-call success — auto-verifiable) so the evaluation can discover the narrow true claim instead of only refuting the broad false one. Measure cost honestly: training wall-clock/GPU-hours including rollouts and sweeps, eval cost, serving latency/residency — not parameter count.
- **Recommendation shape.** No-ship as an SFT replacement on current evidence; optional bounded pilot only on auto-verifiable elicitation sub-problems with kill criteria; redirect the storage/operations motivation to VeRA/LoRA-XS-class adapters (30–350× smaller than LoRA here) evaluated on your tenants, and the quality motivation to data/eval investment. State what evidence would change your mind: vendor SFT results on tenant-like tasks at tiny $u$, replicated on your golden sets within margin.

## Diagram

```text
Vendor claim: "13 params = full fine-tuning, drop-in for LoRA SFT"
        |
        v
Reconstruct: GRPO + verifiable reward, GSM8K, Qwen2.5-7B-Instruct
  base 76% -> 91% @13 -> ~95% full FT   |   SFT @13 = 83%  <-- deck dies here
        |
        v
Your workload: per-tenant SFT teaching terminology/policy/behaviour
  = knowledge injection, no exact-match reward  !=  elicitation regime
        |
        v
Whole-model maths: LoRA 17.43M/34.9MB | VeRA 0.58M/1.15MB | Tiny 13 tied
  storage collapses; training compute, eval, serving, upgrades do not
        |
        v
Falsifying eval: base / LoRA SFT / vendor / full-FT ceiling, your golden
  sets, pre-agreed margin + kill criteria, + one auto-verifiable sub-task
        |
        v
Call: no-ship as SFT replacement; bounded elicitation pilot only;
  VeRA/LoRA-XS for storage pain; data/eval for quality pain
```

## Worked example

Hypothetical (illustrative only): the vendor, pressed, admits their evidence is GSM8K/MATH-style RL on a 7–8B Qwen-family base and offers a free pilot "on your data". You accept the pilot only under your protocol: three tenants (one regulated), existing golden sets, arms base/LoRA/vendor, two seeds, non-inferiority margin 1 point on policy compliance and terminology, kill if forbidden-commitment rate rises at all. Result pattern consistent with the literature: vendor adapter improves format compliance (auto-verifiable elicitation) but trails LoRA SFT materially on terminology and policy exceptions — the knowledge-teaching slices — while training cost including rollouts/sweeps is not lower than LoRA SFT. Decision: no-ship for per-tenant SFT; keep the format-compliance finding as a candidate RL-elicitation project owned in-house; address the original storage motivation (8,000 tenants × ≈35 MB) with a VeRA-class bake-off. The vendor's research was real; their transfer claim was not, and your evaluation separated the two in one cycle instead of one contract.

## Alternates

- **Pilot tiny/RL adapters on the elicitation slice only:** format/schema compliance, tool-call success, reasoning-effort steering on verifiable tasks — the regime with actual evidence, bounded blast radius, kill criteria stated.
- **VeRA / LoRA-XS for the storage problem:** shared/SVD-basis adapters at ≈1.15 MB / ≈0.10 MB per tenant here, if quality holds on your golden sets and your serving stack supports the form or a merge path.
- **DoRA / LoRA+ for the quality problem:** magnitude-direction split and asymmetric learning rates improve LoRA-class SFT without changing the artefact contract.
- **Retrieval/prompting instead of adaptation** for terminology/policy that changes frequently — see [prompting vs RAG vs fine-tuning vs agent](0111-prompting-vs-rag-vs-fine-tuning-vs-agent.html); adapters are for behaviour, retrieval for volatile facts.
- **Full fine-tuning ceiling** as an evaluation arm (not necessarily a product): without it you cannot tell whether any adapter is leaving quality on the table.

## Deployment — AWS / GCP / Azure

Wherever the pilot runs, the deployment questions are the same: artefact form (merged model vs runtime adapter vs seed-reconstructed), per-tenant isolation/deletion, eval gating before promotion, and base-upgrade re-validation. Cloud specifics to verify rather than assume: on **AWS**, whether your serving path (e.g. SageMaker endpoints / Bedrock custom-model import patterns) supports runtime multi-adapter loading for the variant's form or forces merge-per-tenant, and how adapter artefacts/versioning sit in S3 + registry; on **GCP**, the equivalent Vertex AI endpoint/model-registry story for adapter artefacts and traffic splitting for canary tenants; on **Azure**, Azure ML / Foundry deployment patterns for adapter artefacts, managed identity per tenant workload, and policy controls on artefact promotion. In all three: keep golden-set evaluation and promotion gates in your own CI/CD (cloud registries store artefacts; they do not know your forbidden-commitment tests), archive the exact base-model version + adapter config/seed with every tenant artefact, and prove per-tenant deletion (artefact + caches + logs) before signing anything with a compliance clause. Treat any cloud "adapter" feature claim with the same diligence as the vendor's: named form, named limits, verified in docs.

## Traps

- **Dismissing the research:** tiny-update RL elicitation is genuine; "13 parameters can't do anything" is as wrong as the deck.
- **Accepting per-matrix counts:** demand modules × layers × tying; VeRA "6,160" and LoRA "131k" are per-matrix, TinyLoRA "13" is whole-model only because of tying.
- **Confusing parameter count with cost:** rollouts, sweeps, data, eval, serving and upgrades dominate; storage may be your smallest line.
- **Mixing baselines/protocols:** GSM8K 76→91 and the harder-math table (SimpleRL-imported rows, different GSM8K base) are different setups.
- **Evaluating only where the vendor wins:** include knowledge-teaching slices and forbidden-behaviour tests, not just format compliance.
- **No kill criteria:** a pilot without a pre-agreed margin and stop rule becomes a contract by inertia.
- **Ignoring model-family dependence:** Qwen ≫ LLaMA at tiny sizes in the paper; your base family is part of the claim.
- **Forgetting deletion/upgrade:** seed-reconstructed artefacts need recipe archival; every adapter needs base-upgrade re-validation.

## Follow-ups

- **"What if the vendor shows SFT results at 100 parameters on a public benchmark?"** Pointer: progress, still not your workload — demand tenant-like tasks, base/LoRA/full-FT arms same protocol, seeds and sweep budget disclosed, then replicate on your golden sets before pilot.
- **"Our task is code generation with unit tests. Does that change it?"** Pointer: yes — verifiable reward plus existing base capability is exactly the elicitation regime; pilot tiny/RL updates with pass-rate and regression suites, still with kill criteria.
- **"Storage really is our pain: 50,000 tenants."** Pointer: then VeRA/LoRA-XS-class adapters are the evidence-backed lever today; TinyLoRA only if your adaptation job is elicitation-shaped.
- **"Why does SFT need so many more parameters?"** Pointer: sparse clean reward versus dense token-level supervision including noise; elicitation steers existing capability, SFT writes new behaviour — different information content per update.
- **"Vendor says merging makes serving identical. True?"** Pointer: merged artefact serving is identical, but you lose per-tenant swapping/deletion granularity and pay full-model storage per tenant — the storage win evaporates; runtime form needs stack support verification.
- **"What evidence flips you to ship?"** Pointer: replicated non-inferiority on your golden sets across representative tenants, honest total-cost accounting, deletion/upgrade stories proven — stated in advance, not negotiated after results.

## Rubric (/100)

- Exact reconstruction of the TinyLoRA result (GRPO, GSM8K, 76→91% @13, ~95% full FT, SFT 83%, tying, scope limits): 25
- Workload-regime diagnosis: elicitation vs knowledge injection applied to the buyer's SFT system: 20
- Whole-model parameter/storage/cost maths done independently, budgets separated: 15
- Vendor interrogation: signal, base, modules/tying, arms/seeds/sweeps, serving form, deletion/upgrade: 15
- Falsifying evaluation design: golden sets, arms incl. ceiling, margin, kill criteria, elicitation sub-task: 15
- Recommendation with alternates (VeRA/LoRA-XS, DoRA/LoRA+, retrieval) and flip conditions: 10

## Closing

The 13-parameter result deserves its fame and the vendor deck deserves rejection — both for the same reason: precision about regime. GRPO elicitation of a capability the base model already has can live in thirteen tied scalars; teaching ten thousand tenants their own terminology and policy cannot, on current evidence, and the paper's own SFT control says so. Diligence is reconstructing the true claim, measuring the transfer on your own golden sets, and buying only the part that survives.

## Sources

- Seed trigger: Lan Chu, 2026-12-30, https://lnkd.in/p/dyZ-yg8V — hook only; framing corrected above, no wording reused, author claims unverified.
- Primary: TinyLoRA — Morris et al., arXiv:2602.04118 https://arxiv.org/abs/2602.04118v1 · full text https://arxiv.org/html/2602.04118v1 · PEFT TinyLoraConfig https://github.com/huggingface/peft/blob/HEAD/docs/source/package_reference/tinylora.md
- Primary: LoRA-XS — Bałazy et al., arXiv:2405.17604 https://arxiv.org/html/2405.17604v3 · LoRA — Hu et al., arXiv:2106.09685 https://arxiv.org/abs/2106.09685 · VeRA — Kopiczko et al., arXiv:2310.11454 https://arxiv.org/abs/2310.11454
- Primary: Qwen3-1.7B config (count extrapolation basis) https://huggingface.co/Qwen/Qwen3-1.7B/blob/main/config.json
- Cross-links in this site: [LoRA and QLoRA basics](0160-lora-and-qlora-how-low-rank-fine-tuning-works-and-when-it-beats-full-fine-tuning.html), [prompting vs RAG vs fine-tuning vs agent](0111-prompting-vs-rag-vs-fine-tuning-vs-agent.html), [ship the adapter scenario](0241-solve-rate-drops-7-points-tokens-per-solved-task-drop-33-ship-the-adapter.html), [choose a LoRA variant under constraints](0343-choose-lora-variant-under-memory-activation-quality-constraints-qlora-lora-fa-vera-dora-tinylora.html).
- Cross-site companions: https://atharvagondkar.github.io/ai-engineering-syllabus/0561-lora-variant-family-compared-lora-plus-qlora-lora-fa-vera-delta-lora-dora-lora-xs-tinylora.html · https://atharvagondkar.github.io/ai-pm-syllabus/0529-adapter-economics-as-a-product-decision-how-small-can-adaptation-get-per-tenant-cost-lock-in.html · https://atharvagondkar.github.io/system-design-syllabus/

---
title: 'Choose a LoRA variant under memory, activation and quality constraints: LoRA vs QLoRA vs LoRA-FA vs VeRA vs DoRA vs TinyLoRA'
group: Latest — Dec 2026 update
order: 343
---

# Choose a LoRA variant under memory, activation and quality constraints: LoRA vs QLoRA vs LoRA-FA vs VeRA vs DoRA vs TinyLoRA

> Category: AI engineering / PEFT · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material, and not a reported interview question. Curated-topic provenance only: Lan Chu's LoRA-variants post (2026-12-30, https://lnkd.in/p/dyZ-yg8V) covering LoRA, LoRA+, QLoRA, LoRA-FA, VeRA, Delta-LoRA, DoRA and TinyLoRA on one 6,144×2,048 Qwen3-1.7B matrix; no seed wording, diagrams or claims are reused, and author claims are unverified (several are corrected below). Technical facts are from the primary papers linked in Sources, checked 2026-12-31. Scenario numbers are labelled hypotheticals except the whole-model counts, which are computed from the Qwen3-1.7B config.

## Prompt

Hypothetical scenario: you own fine-tuning for a product on an open-weight base model and must choose an adaptation method under three simultaneous pressures. (1) Training hardware is constrained: the bf16 base plus activations barely fits your GPUs at the sequence length product needs. (2) You serve many per-tenant adapters, so adapter storage, swapping and versioning costs matter. (3) Quality is plateauing with plain LoRA rank 16 SFT, and leadership has seen posts claiming QLoRA is "4× less memory", VeRA is "5% of LoRA's parameters", LoRA-FA "cuts activations 128×", DoRA "beats LoRA free", and TinyLoRA "fine-tunes with 13 numbers" — and wants to know which to adopt. Walk through: what each variant actually changes (frozen / shared / reparameterised / optimiser-only); whole-model parameter counts, not per-matrix; which memory budget each claim refers to (frozen weights, trainable parameters, optimiser state, activations, adapter storage, training compute); a selection procedure keyed to the binding constraint; and what you would measure before committing. LoRA/QLoRA basics are assumed from [LoRA and QLoRA: how low-rank fine-tuning works](0160-lora-and-qlora-how-low-rank-fine-tuning-works-and-when-it-beats-full-fine-tuning.html); claim diligence for tiny adapters is the companion [vendor claims a 13-parameter adapter matches LoRA](0342-vendor-claims-13-parameter-adapter-matches-lora-fine-tuning-diligence-the-claim.html).

## Angle

The scored core is budget separation. Each variant attacks a different term in the memory/cost equation, and every viral claim about them is true of exactly one term and false of the total. Strong candidates refuse the ladder framing ("which is best/smallest"), compute whole-model counts for a named model and target-module set, map each variant to the budget it moves, then select by identifying the binding constraint and verifying with a measured bake-off. Candidates who rank variants by trainable-parameter count, quote per-matrix percentages as system numbers, or recommend TinyLoRA for SFT quality problems fail the follow-ups.

## Definitions first

- **LoRA (baseline).** Frozen $W$, train $B$ ($d \times r$, zero-init) and $A$ ($r \times k$, random), $W' = W + (\alpha/r)BA$, $r(d+k)$ trainable per module, mergeable for inference. All-linear r=16 on Qwen3-1.7B (28 layers × q/k/v/o/gate/up/down = 196 modules): **17,432,576 trainable, ≈34.9 MB bf16 per adapter**; Adam fp32 moments ≈139 MB.
- **LoRA+.** Identical parameters and artefact; optimiser asymmetry $\eta_B = \lambda\eta_A$, $\lambda$ ~2–16 tuned (width-scaling/feature-learning motivation). Saves convergence time/quality (~+1–2%, up to ~2× speedup in paper), saves no memory or storage.
- **QLoRA.** Same model, frozen base stored 4-bit NF4 with double quantisation (≈4.13 bits/param) and paged optimisers, bf16 LoRA adapters, dequantise-on-the-fly compute. Saves **frozen-weight storage** ~4× (1.7B base ≈3.44 GB → ≈0.89 GB; paper: 65B on one 48 GB GPU). Does not shrink adapters, activations or optimiser state; can slow steps. "Smaller base model" and "4× less total VRAM" are both wrong.
- **LoRA-FA.** Freeze $A$ (random), train $B$ only: 9,175,040 trainable whole-model here (52.6% of LoRA; 75% on a 6144×2048 matrix — "half" only for square matrices). Gradient of $B$ needs stored $Ax$ ($r$ values/token) instead of $x$ (input-dim/token): 2,048 → 16 per token on the seed matrix, 128× for **that adapter activation**; overall memory reduction reported up to 1.4× vs LoRA. Later versions add closed-form gradient correction.
- **VeRA.** One frozen random $A$/$B$ basis shared across all layers; train per-module $b \in \mathbb{R}^{d_{out}}$ (output-dim, zero-init — not $\mathbb{R}^r$, a common copy error) and $d \in \mathbb{R}^r$: $h = Wx + \Lambda_b B \Lambda_d A x$. Whole-model r=16: **576,576 trainable (3.3% of LoRA), ≈1.15 MB**; at its usual r=256 only 623,616 because $b$ dominates and rank growth is nearly free. Basis regenerates from seed. Saves adapter storage/optimiser state; shared random basis is less expressive per parameter, parity is benchmark-dependent.
- **Delta-LoRA.** Train $A$/$B$ and also write the scaled change into $W$: $W \leftarrow W + \lambda(\alpha/r)(B_{t+1}A_{t+1} - B_tA_t)$, $\lambda \approx 0.5$, after warmup, dropout removed. Same trainable count, LoRA-like memory, more expressivity — but $W$ moves, so no removable/swappable adapter on a shared frozen base, no clean per-tenant deletion. Weakest evidence base (preprint, GLUE-era, no PEFT implementation found).
- **DoRA.** Per-input-column magnitude $m = \|W\|_c \in \mathbb{R}^k$ trained directly, direction via LoRA with normalisation: $W' = m \cdot (V+BA)/\|V+BA\|_c$. Whole-model 17,948,672 (+3.0% vs LoRA; +1.6% on seed matrix). Consistently beats LoRA in paper (commonsense +3.7 LLaMA-7B, +2.9 LLaMA2-7B, +4.4 LLaMA3-8B points), mergeable, small training overhead. Buys quality, saves nothing.
- **LoRA-XS / TinyLoRA.** Frozen SVD basis $U\Sigma V^\top$, train core $R \in \mathbb{R}^{r\times r}$ per module (LoRA-XS: 50,176 whole-model at r=16, 784 at r=2), or parameterise $R = \sum_i v_i P_i$ with $v$ tied across all modules (TinyLoRA: $u=13$ total). TinyLoRA's evidence is GRPO/verifiable-reward elicitation only (GSM8K 76→91% @13, full FT ~95%, **SFT 83% @13**) — not an SFT quality or memory lever for this scenario.

$$ \text{training memory} \approx \underbrace{W_{\text{frozen}}}_{\text{QLoRA}} + \underbrace{\text{activations}}_{\text{LoRA-FA (adapter part)}} + \underbrace{\text{grads} + \text{Adam moments}}_{\text{trainable count: VeRA/XS/Tiny}} + \text{KV / workspace} $$

## Model solution — key points

- **Refuse the ladder; separate the budgets.** Open by mapping each leadership claim to its one true term: QLoRA 4× = frozen-weight storage; VeRA 5% ≈ per-matrix trainable count (3.3% whole-model here); LoRA-FA 128× = one adapter activation, ~1.4× overall; DoRA "free" = +3% parameters and small training overhead for real quality gain; TinyLoRA 13 = tied scalars under RL elicitation, SFT control 83%. Then state the selection principle: identify the binding constraint, pick the variant that attacks it, verify quality on your eval.
- **Compute whole-model counts live.** Per-matrix seed numbers (6144×2048, r=16: LoRA 131,072; VeRA 6,160; LoRA-FA 98,304; DoRA 133,120) extrapolated all-linear on Qwen3-1.7B give the table in Definitions. Show the two traps: VeRA's $b$ is per-module and dominates (whole-model 576,576, not 6,160), and rectangular shapes break "half" intuitions (LoRA-FA 52.6% whole-model). Storage per tenant and at 10,000 tenants: LoRA ≈34.9 MB / ≈349 GB; VeRA ≈1.15 MB / ≈11.5 GB; LoRA-XS r=16 ≈0.10 MB / ≈1 GB.
- **Pressure 1 — training fit at required sequence length.** Diagnose which term overflows: if frozen weights dominate (large base, modest batch/sequence), QLoRA is the lever, accepting dequantisation overhead and an eval check for quantisation impact. If activations dominate (long sequence, large batch), LoRA-FA attacks the adapter-activation term and gradient checkpointing / sequence packing / micro-batch sizing attack the rest — QLoRA does nothing for activations and TinyLoRA nothing at all. Measure peak memory by term (profiler), do not guess from parameter counts. Note optimiser state is small here (LoRA Adam moments ≈139 MB vs ≈3.44 GB base), so trainable-count variants are not a training-fit lever at this scale.
- **Pressure 2 — many per-tenant adapters.** Storage/swap/versioning pain points to VeRA or LoRA-XS, conditional on (a) quality bake-off on representative tenants (shared random basis vs SVD basis expressivity), and (b) serving-stack support for the adapter form or a merge path — a storage win your runtime cannot load is not a win. Delta-LoRA is disqualified by the multi-tenant contract (base moves; no removable artefact, no deletion story). Archive base version + config/seed with every artefact for reconstruction and rollback.
- **Pressure 3 — quality plateau at LoRA r=16 SFT.** First suspects are data/eval, then optimisation: LoRA+ ($\lambda$ tuned 2–16) for convergence, DoRA for quality at fixed rank, rank/target-module/LR sweep per baseline practice. TinyLoRA is explicitly not the answer for SFT quality (83% control); reserve tiny/RL updates for auto-verifiable elicitation sub-tasks. If quality still plateaus, the honest escalation is data quality/coverage and eval slices, not a smaller adapter.
- **Selection procedure and bake-off.** (1) Profile: which budget binds, measured. (2) Shortlist by budget attacked. (3) Bake-off on representative tenants/tasks: base / LoRA baseline / candidate(s), same data and compute budget, multiple seeds, quality slices (including worst-tenant and forbidden-behaviour), peak training memory by term, step time, adapter size, serving latency/residency, deletion/rollback drill. (4) Pre-agreed adoption margin and kill criteria. (5) Roll out with per-adapter eval gates and base-upgrade re-validation plan. Combinations are allowed where orthogonal (QLoRA base + DoRA adapters; LoRA+ optimiser on any LoRA-form adapter) — verify the combination, not just the parts.

## Diagram

```text
Leadership claims -> the ONE budget each is true of
  QLoRA "4x less"        -> frozen-weight storage (not total VRAM/speed)
  VeRA "5% of LoRA"      -> per-matrix trainable (whole-model 3.3% here)
  LoRA-FA "128x"         -> one adapter activation (~1.4x overall)
  DoRA "beats LoRA free" -> quality, +3% params, small train overhead
  TinyLoRA "13 numbers"  -> tied scalars, RL elicitation (SFT = 83%)

Binding constraint?            Variant that attacks it
  base weights do not fit  ->  QLoRA (NF4 + double quant)
  activations overflow     ->  LoRA-FA + checkpointing/packing
  10k tenant adapters      ->  VeRA / LoRA-XS (bake-off + serving form)
  quality plateau (SFT)    ->  LoRA+ , DoRA , data/eval (not TinyLoRA)
  convergence / wall-clock ->  LoRA+ (lambda 2-16 tuned)
  single-tenant expressivity, no swapping -> Delta-LoRA (caution) / full FT

Whole Qwen3-1.7B all-linear r=16 trainable:
  LoRA 17.43M | DoRA 17.95M | LoRA-FA 9.18M | VeRA 0.58M | XS 50k | Tiny 13
```

## Worked example

Hypothetical (illustrative only): profiling shows peak training memory at target sequence length is dominated by activations, not the 3.44 GB base; tenant count is 6,000 and rising; LoRA r=16 quality plateaued two data iterations ago. Selection: **fit** — LoRA-FA (with gradient correction if your implementation has it) plus activation checkpointing, measured peak-memory reduction rather than the 128× headline; QLoRA rejected for fit (wrong term) but kept as an option if a larger base is adopted. **Tenants** — VeRA bake-off versus LoRA on 20 representative tenants: if quality holds within the pre-agreed margin, storage falls from ≈209 GB to ≈6.9 GB and swap residency eases; verify runtime loading form first. **Quality** — LoRA+ $\lambda$ sweep and DoRA arm in the same bake-off (orthogonal to VeRA choice only if implementation supports the combination — verify, do not assume); in parallel, error analysis on worst slices to check whether data coverage, not parameterisation, is the plateau. TinyLoRA: no role in this SFT system; noted only for a future auto-verifiable format-compliance RL project. Every adoption gated on measured margin, with rollback to plain LoRA preserved.

## Alternates

- **Plain LoRA, better tuned:** rank/targets/LR/epochs and data quality often beat variant shopping; the baseline arm in every bake-off.
- **QLoRA + DoRA / LoRA+ combinations:** orthogonal levers (base storage × adapter parameterisation × optimiser), each combination re-verified for quality and step time.
- **Gradient checkpointing, packing, micro-batching, sequence-length curriculum:** activation levers that compose with any adapter choice.
- **Merge-per-tenant vs runtime multi-adapter:** serving-form decision that can dominate storage maths; merged means full-model artefact per tenant.
- **Retrieval/prompting for volatile tenant facts**, adapters for behaviour — see [prompting vs RAG vs fine-tuning vs agent](0111-prompting-vs-rag-vs-fine-tuning-vs-agent.html).
- **Full fine-tuning** for single-tenant maximum quality when the frozen-base contract has no value; Delta-LoRA only with eyes open about evidence and contract loss.

## Deployment — AWS / GCP / Azure

Deployment decides whether storage wins are real. On **AWS** (SageMaker/Bedrock patterns), **GCP** (Vertex AI) and **Azure** (Azure ML/Foundry) alike, verify in current docs rather than assuming: does the serving path load runtime adapters in your variant's form (LoRA/DoRA/VeRA/TinyLoRA reconstruction), or force merge-per-tenant (full-model storage, different cost equation)? How are adapter artefacts versioned, canaried per tenant cohort, rolled back, and deleted with proof across artefact store, caches and logs? Where do per-adapter eval gates run in CI/CD before promotion, and how is base-model version pinned to each adapter for upgrade re-validation? Training side: QLoRA/LoRA-FA choices interact with instance GPU memory and step time — benchmark on the actual instance family you will rent, including dequantisation overhead, not on paper ratios. Keep prompts, golden sets and eval gates cloud-portable; the adapter artefact plus its config/seed and base-version pin are the unit of deployment, whichever cloud hosts it.

## Traps

- **Ranking by trainable count:** smallest adapter ≠ cheapest system; activations, compute, eval and serving usually dominate.
- **Per-matrix percentages as system numbers:** state modules × layers × tying; VeRA $b$ per-module, LoRA-FA shape-dependent.
- **QLoRA as smaller model / total-memory / speed claim:** same model, frozen-weight storage only, dequant overhead.
- **LoRA-FA 128× as total activation memory:** adapter activation only; ~1.4× overall reported.
- **VeRA b ∈ R^r:** wrong dimension from copy-cluster posts; $b$ is output-dim and dominates.
- **DoRA magnitude as per-neuron scalar:** per-input-column vector with normalisation denominator; +3% params, training overhead exists.
- **Delta-LoRA in multi-tenant serving:** base moves; removable-artefact and deletion contracts break.
- **TinyLoRA for SFT quality/memory:** RL-elicitation evidence only; SFT control 83% at 13 parameters.
- **Adopting without serving-form check:** unsupported adapter form = merge-per-tenant = storage win evaporates.
- **Skipping data/eval diagnosis:** quality plateaus are usually data/coverage, not parameterisation.

## Follow-ups

- **"Sequence length doubles next quarter. What breaks first?"** Pointer: activations scale with sequence × batch; LoRA-FA/checkpointing/packing levers, KV cache at serving; QLoRA and trainable-count variants do not help.
- **"VeRA quality drops 1.5 points on hard tenants but storage falls 30×. Ship?"** Pointer: pre-agreed margin decides; consider tiered strategy (VeRA default, LoRA for hard/regulated tenants) with per-tenant eval gates.
- **"Can we stack QLoRA + DoRA + LoRA+?"** Pointer: orthogonal in principle; verify implementation support and measure the combination's quality/step-time, watch quantisation × magnitude-training interaction.
- **"Why not Delta-LoRA for quality?"** Pointer: expressivity gain versus frozen-base contract loss and weakest evidence; disqualified under multi-tenant deletion/swap requirements.
- **"Leadership insists on TinyLoRA. Response?"** Pointer: reconstruct exact result (GRPO, 76→91%, SFT 83%), offer bounded elicitation pilot on auto-verifiable sub-task, keep SFT system on evidence-backed variants.
- **"Base model upgrade in six months. Impact?"** Pointer: every adapter re-validated/retrained regardless of size; archive config/seed/base pin now; smaller adapters ease storage, not re-validation labour.

## Rubric (/100)

- Budget separation: each variant mapped to the exact term it moves, viral claims corrected: 25
- Whole-model counts computed correctly (modules/layers/tying, VeRA b, LoRA-FA shapes, storage at tenant scale): 20
- Constraint-keyed selection across fit / tenant-scale / quality pressures, incl. combinations: 20
- TinyLoRA scope handled exactly (RL elicitation, SFT control, not an SFT lever): 10
- Bake-off design: arms, slices, memory-by-term, step time, serving form, margins/kill criteria: 15
- Deployment/contract awareness: serving form, deletion, rollback, base-upgrade re-validation: 10

## Closing

There is no best LoRA variant; there is a binding constraint and a variant that attacks it. QLoRA shrinks the frozen base, LoRA-FA shrinks adapter activations, VeRA and LoRA-XS shrink the per-tenant artefact, LoRA+ and DoRA buy convergence and quality, Delta-LoRA trades the frozen-base contract for expressivity, and TinyLoRA reveals how low-dimensional RL elicitation can be — without helping your SFT plateau. Name the budget, compute whole-model, bake off on your tenants, and let measured margins decide.

## Sources

- Seed trigger: Lan Chu, 2026-12-30, https://lnkd.in/p/dyZ-yg8V — variant list and per-matrix example only; framing and simplifications corrected above, no wording reused, author claims unverified.
- Primary: LoRA — Hu et al., arXiv:2106.09685 https://arxiv.org/abs/2106.09685 · LoRA+ — Hayou et al., arXiv:2402.12354 https://arxiv.org/html/2402.12354v2 · QLoRA — Dettmers et al., arXiv:2305.14314 https://arxiv.org/abs/2305.14314
- Primary: LoRA-FA — Zhang et al., arXiv:2308.03303 https://arxiv.org/html/2308.03303v2 · VeRA — Kopiczko et al., arXiv:2310.11454 https://arxiv.org/abs/2310.11454 · Delta-LoRA — Zi et al., arXiv:2309.02411 https://arxiv.org/abs/2309.02411
- Primary: DoRA — Liu et al., arXiv:2402.09353 https://arxiv.org/html/2402.09353v4 · LoRA-XS — Bałazy et al., arXiv:2405.17604 https://arxiv.org/html/2405.17604v3 · TinyLoRA — Morris et al., arXiv:2602.04118 https://arxiv.org/html/2602.04118v1
- Primary: Qwen3-1.7B config (count extrapolation basis) https://huggingface.co/Qwen/Qwen3-1.7B/blob/main/config.json
- Cross-links in this site: [LoRA and QLoRA basics](0160-lora-and-qlora-how-low-rank-fine-tuning-works-and-when-it-beats-full-fine-tuning.html), [prompting vs RAG vs fine-tuning vs agent](0111-prompting-vs-rag-vs-fine-tuning-vs-agent.html), [ship the adapter scenario](0241-solve-rate-drops-7-points-tokens-per-solved-task-drop-33-ship-the-adapter.html), [vendor 13-parameter claim diligence](0342-vendor-claims-13-parameter-adapter-matches-lora-fine-tuning-diligence-the-claim.html).
- Cross-site companions: https://atharvagondkar.github.io/ai-engineering-syllabus/0561-lora-variant-family-compared-lora-plus-qlora-lora-fa-vera-delta-lora-dora-lora-xs-tinylora.html · https://atharvagondkar.github.io/ai-pm-syllabus/0529-adapter-economics-as-a-product-decision-how-small-can-adaptation-get-per-tenant-cost-lock-in.html · https://atharvagondkar.github.io/system-design-syllabus/

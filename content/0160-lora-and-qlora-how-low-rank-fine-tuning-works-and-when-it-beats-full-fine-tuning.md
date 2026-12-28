---
title: LoRA and QLoRA: how low-rank fine-tuning works and when it beats full fine-tuning
group: AI Engineering
order: 160
---
# LoRA and QLoRA: how low-rank fine-tuning works and when it beats full fine-tuning

> Category: Post-training / PEFT · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Explain how LoRA adapts a large model by training only low-rank matrices, what QLoRA adds with quantisation, and how you would decide between LoRA, QLoRA, full fine-tuning and not fine-tuning at all for a production use case.

## Angle

Seed LoRA concept from the author's 10-concepts post for AI/ML engineers; curated concept, not a reported company question. Tests mechanism plus production decision-making.

## Model solution — key points

- LoRA freezes the pretrained weight matrix W and learns a low-rank update delta-W = B times A, where A projects down to rank r and B projects back up; with r far smaller than the model dimension, trainable parameters drop by orders of magnitude while the base model stays untouched.
- The low-rank bet is empirical: task adaptation appears to live in a low intrinsic-dimensional subspace, so a rank of roughly 8-64 often captures most of the gain; rank is a capacity knob you tune against validation quality and overfitting, not a magic constant.
- Training economics change: gradients and optimiser states exist only for the adapters, so memory and checkpoint size shrink dramatically, multiple task adapters can share one served base model, and swapping behaviour becomes loading a small adapter instead of a whole model.
- QLoRA quantises the frozen base model to 4-bit (NF4) and trains LoRA adapters on top, so a model that needed multiple high-memory GPUs for full fine-tuning can be adapted on a single large consumer/prosumer GPU, at some speed and quality cost from dequantisation during the forward pass.
- Serving has two modes: merge the adapter into the base weights for zero extra inference latency, or keep adapters separate for multi-tenant/task switching with a small overhead; merging is usually right for one stable production behaviour.
- Choose full fine-tuning when you need deep capability or knowledge shifts, have the data and compute, and can afford separate served models; choose LoRA/QLoRA for behaviour, format and domain style adaptation, fast iteration, and many variants on one base.
- Choose no fine-tuning when the gap is fresh facts, citations or permissions (that is retrieval), when prompting already meets the eval bar, or when you lack representative training data; fine-tuning on weak data bakes in the weaknesses.
- Validate like production: held-out evals versus the base model and versus prompting, check catastrophic forgetting on general tasks, watch adapter rank/learning-rate overfitting, and version adapters with their training data snapshot for rollback.

## Worked example

For a 7B model, full fine-tuning must store weights, gradients and Adam states for all 7B parameters, typically well over 80GB in mixed precision. LoRA at rank 16 on attention and MLP projections trains only tens of millions of parameters, and QLoRA additionally stores the frozen base in 4-bit (roughly 3.5-4GB for weights), making single-GPU adaptation feasible; you then merge or serve the adapter and compare evals against the base.

## Alternates — when each wins

- **Full fine-tuning** — Use for large, high-quality datasets and deep domain/capability change where serving a dedicated model is acceptable.
- **Retrieval plus prompting** — Use when the deficit is knowledge freshness, citations or permissions rather than behaviour.

## Common traps

- Saying LoRA 'trains a smaller model' instead of low-rank updates to frozen weights.
- Treating QLoRA's 4-bit base as lossless; it trades some quality/speed for memory.
- Fine-tuning to inject frequently changing facts that belong in retrieval.
- Picking rank by folklore without validation or forgetting checks.
- Forgetting serving: unmerged adapters, versioning and rollback in production.

## Follow-ups

- **Which layers do you apply LoRA to, and does it matter?** — Commonly attention q/v or all linear layers; broader targeting (including MLP) usually helps capacity at more parameters, so ablate on your eval set rather than copying a recipe.
- **How do you pick rank and learning rate?** — Start modest (r 8-32, alpha roughly 2r as a scaling convention), sweep on validation, watch train/validation gap; higher rank with little data overfits faster.
- **Can LoRA teach the model new knowledge?** — It can shift style and surface patterns and memorise some facts, but reliably updatable, citable knowledge belongs in retrieval; test factual recall separately from format gains.
- **How do multiple adapters for different customers work in serving?** — One base model with per-request adapter selection where the serving stack supports it, strict tenant isolation, and merged models for the highest-traffic tenants if latency demands.
- **What is the difference between LoRA and prompt tuning / prefix tuning?** — Prompt/prefix tuning learns soft tokens in embedding space only; LoRA modifies weight updates across layers, generally stronger capacity for behaviour change at still-small parameter counts.
- **When does quantisation hurt enough to avoid QLoRA?** — When evals show quality loss on your task versus 8/16-bit LoRA, or training throughput dequantisation dominates; measure, since sensitivity is task and model dependent.

## Closing (60–90 seconds)

LoRA buys most of fine-tuning's behaviour change at a fraction of the memory and serving cost, QLoRA buys it on far smaller hardware, and I would still reach for retrieval or prompting first when the problem is knowledge rather than behaviour.

## Source

Paraphrased from: Stanislav Beliaev — LinkedIn — [source post](https://www.linkedin.com/posts/stasbel_10-concepts-every-aiml-engineer-should-know-activity-7333800934193405952-lWDL)

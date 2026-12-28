---
title: LLM inference system for a 70B model within a 2-second target
group: System Design
order: 159
---
# LLM inference system for a 70B model within a 2-second target

> Category: AI system design / inference · Difficulty: hard · Company: TCS (claimed in post, unverified) · Status: unverified claim

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

How would you design the inference system? (Post frames a 70B model with a 2-second target: quantisation, GPU cluster, continuous batching, KV cache, queueing/autoscaling, semantic caching.)

## Angle

Company attribution is author's claim; near existing vLLM/batching titles — differentiated by 70B+2s constraint. Flagged near-neighbour.

## Model solution — key points

- Diagram: Client -> API gateway (auth, rate limit, admission control) -> request queue (priority) -> router (prefix/cache-aware) -> GPU serving pool (vLLM/TensorRT-LLM, tensor parallel) streaming tokens via SSE; semantic/prompt cache; metrics (TTFT/TPOT, KV usage) -> autoscaler.
- Budget the 2s: TTFT vs tokens/sec — define output length assumption; streaming makes perceived latency TTFT, total depends on decode rate.
- Quantise 70B (INT8/FP8/AWQ) to fit fewer GPUs, validate quality on eval set; tensor parallelism only as needed (communication overhead).
- Continuous batching + PagedAttention KV management; admission control/scheduling by priority and context length to protect p99.
- Caching layers: prompt/prefix KV reuse, semantic cache with correctness threshold + invalidation; spot capacity only for batch tier.
- Scaling: Scale = GPU pool sizing from tokens/s demand and KV memory per concurrent sequence; queue absorbs bursts, autoscale on queue depth/TTFT not CPU; multi-region routing for capacity/DR.
- AWS/GCP/Azure: AWS: EKS/ECS GPU (p5/g6) + ALB + ElastiCache + SQS; or Bedrock for managed. GCP: GKE GPU (H100/L4) + Memorystore + Pub/Sub; or Vertex AI. Azure: AKS GPU + Azure Cache + Service Bus; or Azure OpenAI. Self-host vs managed is explicit trade-off.

## Worked example

70B FP16 weights ~140GB; INT8 ~70GB, INT4 ~35GB (post's figures) — fits 1x80GB GPU at INT8 leaving KV headroom, vs multi-GPU FP16; state quality check required.

## Alternates — when each wins

- **Managed API (Bedrock/Vertex/Azure OpenAI)** — When GPU ops/capacity risk outweigh unit cost; still design queue/cache/admission.
- **Small distilled model fleet** — Narrow task distribution; cheaper/faster, quality ceiling.

## Common traps

- Quoting tokens/s without TTFT/TPOT/output-length assumptions.
- Semantic cache returning wrong-but-similar answers with no threshold/invalidation.
- Autoscaling on CPU for GPU workload; cold-start model load ignored.
- Spot instances for latency-critical tier without fallback.

## Follow-ups

- **Traffic 10x spike?** — Admission control, priority shedding, queue with honest wait, burst to managed API.
- **Long-context requests starve others?** — Separate pools/quotas by context length, chunked prefill, max-token policies.
- **Model update rollout?** — Shadow/canary by traffic %, eval gate, instant rollback weights.
- **Cost per request too high?** — Quantise, batch, cache, route simple prompts to small model, measure $/1k tokens.
- **GPU OOM under concurrency?** — KV budget admission, cap sequences/context, preemption policy.
- **Multi-tenant fairness?** — Per-tenant quotas/priorities, noisy-neighbour isolation.

## Closing (60–90 seconds)

Meet 2s by budgeting TTFT+decode, quantising to fit, batching continuously, and admitting only what KV memory can serve.

## Source

Paraphrased from: Akhila G (LinkedIn post) — [source post](https://www.linkedin.com/posts/akhila-g_this-was-asked-at-tcs-in-a-genai-interview-activity-7486969890063650816-Y-En)

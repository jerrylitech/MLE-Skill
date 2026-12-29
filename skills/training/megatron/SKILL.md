---
name: mle-megatron
description: >-
  Megatron-Core / Megatron-LM large-scale distributed training workflow. Use when
  configuring 3D/5D parallelism (TP, PP, DP, CP, EP), Sequence Parallelism,
  interleaved pipeline schedules, or profiling MFU and communication overlap.
---

# Megatron Engineering Skill

## Core Mental Model
- **Match parallelism axes to hardware topology**:
  - **TP (Tensor Parallelism)** + **SP (Sequence Parallelism)**: keep strictly within high-bandwidth intra-node NVLink (`TP <= 8`).
  - **PP (Pipeline Parallelism)**: scale across nodes; use interleaved 1F1B (`num_layers_per_virtual_pipeline_stage`) to shrink pipeline bubbles.
  - **CP (Context Parallelism)**: shard long sequences across attention (`ring-attention` / `all-gather` KV) when activation memory dominates.
  - **EP (Expert Parallelism)**: shard MoE experts across ranks with `all-to-all` token dispatch; balance load with auxiliary loss / aux-loss-free bias.
  - **DP (Data Parallelism / Distributed Optimizer)**: replicate remaining capacity and shard optimizer states across DP ranks.

## Key Primitives & Workflows
1. **Topology Sizing**:
   - `world_size = TP * PP * CP * DP` (and `EP` divides `DP * CP` or dedicated MoE group).
   - Keep `micro_batch_size` large enough to saturate Tensor Cores while keeping `num_microbatches >> PP` (typically `>= 4 * PP`) so bubble fraction `≈ (PP - 1) / (M + PP - 1)` stays low.
2. **Communication Overlap**:
   - Enable `--tp-comm-overlap`, `--overlap-grad-reduce`, and `--overlap-param-gather` (with `--use-distributed-optimizer`).
3. **Data & Format**:
   - Pre-tokenize into indexed binary datasets (`.bin` / `.idx`) or pack sequences with `--reset-position-ids` / `--reset-attention-mask` (`THD` format via TransformerEngine).

## Production Pitfalls
- **Cross-node TP**: running `TP > GPUs_per_node` over InfiniBand/RoCE destroys MFU due to per-layer `all-reduce` latency.
- **Unbalanced PP stages**: embedding + LM head + loss on first/last stage can OOM; use `--untie-embeddings-and-output-weights` or adjust `--decoder-first-pipeline-num-layers`.
- **MoE token drop / load imbalance**: monitor `moe_expert_load` and `all-to-all` time; tune `moe_router_topk` and capacity factor.

## Verification Checklist
- [ ] `TP * PP * CP * DP == world_size` and `TP <= GPUs_per_node`.
- [ ] TFLOPs/GPU and MFU are logged and stable across steps (no straggler rank).
- [ ] Packed-sequence attention masks prevent cross-document leakage.

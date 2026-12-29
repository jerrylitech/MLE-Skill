---
name: mle-deepspeed
description: >-
  DeepSpeed ZeRO optimization and offloading workflow. Use when configuring
  ZeRO-1/2/3, CPU or NVMe offload, gradient accumulation, DeepSpeed JSON
  configs, or diagnosing communication bottlenecks and checkpoint consolidation.
---

# DeepSpeed Engineering Skill

## Core Mental Model
- **ZeRO stages trade communication for memory**:
  - **ZeRO-1**: shards optimizer states (4× memory reduction on optimizer, same comm as DDP).
  - **ZeRO-2**: shards optimizer states + gradients (minimal comm overhead vs ZeRO-1).
  - **ZeRO-3**: shards optimizer states + gradients + model weights (1.5× comm volume from `all-gather` on forward/backward, enables models larger than single-GPU VRAM).

## Key Primitives & Workflows
1. **Stage Selection**:
   - Start with **ZeRO-2** whenever weights + activations fit on a single GPU; move to **ZeRO-3** only when weight sharding is required.
   - Enable `overlap_comm: true`, `contiguous_gradients: true`, and tune `reduce_bucket_size` / `stage3_prefetch_bucket_size`.
2. **Offloading (`CPU` / `NVMe`)**:
   - Use `offload_optimizer` (`device: "cpu"`, `pin_memory: true`) before offloading parameters (`offload_param`), as parameter offload heavily throttles step time.
3. **Activation Checkpointing**:
   - Configure `partition_activations: true` and `cpu_checkpointing: false` first; keep `synchronize_checkpoint_boundary: false` unless debugging.
4. **Checkpointing**:
   - ZeRO-3 saves per-rank shards (`zero_pp_rank_*`); convert to consolidated FP32/BF16 weights via `zero_to_fp32.py` before inference or HF export.

## Production Pitfalls
- **HF Trainer / `accelerate` config mismatch**: ensure `train_micro_batch_size_per_gpu`, `gradient_accumulation_steps`, and `world_size` match `"auto"` or explicit values consistently.
- **ZeRO-3 `gather` deadlocks**: never call `model.eval()` or access `param.data` on only a subset of ranks; use `deepspeed.zero.GatheredParameters(params)` across all ranks.
- **Slow CPU offload**: caused by insufficient pinned host RAM or missing `Adam` CPU fused kernels (`DeepSpeedCPUAdam`).

## Verification Checklist
- [ ] `ds_report` confirms CUDA, NCCL, and `cpu_adam` extensions are available.
- [ ] Effective global batch size (`micro_batch * grad_accum * world_size`) is verified in logs.
- [ ] `zero_to_fp32.py` round-trip produces loadable weights matching validation loss.

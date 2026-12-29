---
name: mle-pytorch
description: >-
  PyTorch distributed training and performance engineering workflow. Use when
  configuring DDP or FSDP2, mixed precision (BF16/FP16), torch.compile,
  activation checkpointing, or debugging OOM, NaN gradients, and NCCL hangs.
---

# PyTorch Engineering Skill

## Core Mental Model
- **Single-GPU baseline first**: verify loss curve, throughput, and numerical stability on 1 GPU before scaling out.
- **Memory budget** = Weights + Gradients + Optimizer States (`AdamW` = 12–16 bytes/param in FP32) + Activations (batch × seq_len × hidden × layers).
- **Compute vs. communication**: overlap `all-reduce` / `reduce-scatter` with backward pass; avoid CPU–GPU syncs (`.item()`, `print(tensor)`, dynamic indexing) inside the training step.

## Key Primitives & Workflows
1. **Mixed Precision (AMP)**:
   - Prefer `torch.bfloat16` on Ampere+ GPUs (no `GradScaler` needed, wider dynamic range).
   - Keep master weights, optimizer states, norms, and softmax/loss reductions in FP32.
2. **Distributed Scaling (`DDP` vs `FSDP2`)**:
   - **DDP**: model fits on 1 GPU; replicates parameters, buckets gradient `all-reduce`.
   - **FSDP2 (`fully_shard`)**: shards parameters, gradients, and optimizer states across ranks; wrap at transformer-block granularity and prefetch next layer.
3. **Activation Checkpointing & `torch.compile`**:
   - Apply selective activation checkpointing on attention/MLP blocks before reducing micro-batch size.
   - Use `torch.compile(model, mode="reduce-overhead")` or default mode after shapes stabilize.

## Production Pitfalls
- **Silent rank divergence**: unseeded RNG or uneven data shards across ranks causes NCCL collective timeouts. Always set `DistributedSampler(epoch)` and deterministic/rank-offset seeds.
- **OOM from fragmentation**: set `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` and avoid variable sequence-length spikes without bucketing/padding caps.
- **Gradient norm spikes / NaNs**: inspect `clip_grad_norm_` return value, check masked-token division by zero (`loss_mask.sum().clamp(min=1)`), and verify `eos_token` / padding masks.

## Verification Checklist
- [ ] `torchrun --nproc_per_node=N` runs 10 steps with deterministic loss and zero NCCL warnings.
- [ ] `torch.cuda.max_memory_allocated()` stays < 85% of VRAM under max sequence length.
- [ ] Checkpoint save/resume restores model, optimizer, scheduler, and dataloader state identically.

---
name: mle-ms-swift
description: >-
  ms-swift post-training workflow for LLMs and MLLMs. Use when running SFT,
  DPO, GRPO, or multimodal (vision/audio) fine-tuning with swift sft / swift
  rlhf / swift infer / swift export across LoRA, DeepSpeed, and Megatron.
---

# ms-swift Engineering Skill

## Core Mental Model
- **Unified post-training CLI** (`swift sft`, `swift rlhf`, `swift infer`, `swift export`) supporting 600+ LLMs/MLLMs with consistent chat templates, dataset schemas, and distributed backends (`DDP`, `DeepSpeed`, `Megatron-SWIFT`, `vLLM` rollout).

## Key Primitives & Workflows
1. **Dataset Schema & Templates**:
   - Standardize data into `messages` (`system`, `user`, `assistant`, plus `images`/`audios`/`videos` for MLLMs) or `chosen`/`rejected` pairs for DPO.
   - Verify `--template` matches the exact model family (`qwen2_5`, `qwen3`, `glm4`, etc.) before launching full runs.
2. **SFT (`swift sft`)**:
   - Choose `--train_type lora` vs `--train_type full`.
   - Use `--packing true` + `--attn_impl flash_attn` for high token throughput on variable-length SFT data.
   - Set `--loss_scale` when weighting specific turns or tool-call tokens.
3. **RL / Preference (`swift rlhf`)**:
   - **DPO**: `--rlhf_type dpo --beta 0.1` with `--ref_model` (or LoRA adapter disable).
   - **GRPO**: `--rlhf_type grpo` with custom reward functions (`--external_plugins`) and `--use_vllm true` (`vllm_mode colocate` or `server`) for fast rollout generation.
4. **Export & Serving**:
   - Merge LoRA with `swift export --adapters <ckpt> --merge_lora true`.

## Production Pitfalls
- **Template mismatch**: wrong chat template silently corrupts system/tool delimiters and collapses eval accuracy. Always inspect 2–3 tokenized samples (`loss_mask` / `labels != -100`).
- **GRPO rollout bottleneck**: synchronous HF `generate()` is 5–10× slower than `vLLM` server/colocate mode; size GPU memory split (`--vllm_gpu_memory_utilization`) carefully.
- **Multimodal resolution blow-up**: cap `--max_pixels` / audio duration in preprocessing to prevent single-sample OOM spikes.

## Verification Checklist
- [ ] Print first tokenized batch and verify only assistant/target tokens have `labels != -100`.
- [ ] Smoke-test 20 steps with `--max_steps 20` and checkpoint save before full cluster run.
- [ ] Run `swift infer` on merged checkpoint and compare against baseline on held-out eval.

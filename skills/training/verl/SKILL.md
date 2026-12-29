---
name: mle-verl
description: >-
  verl (Volcano Engine Reinforcement Learning) HybridFlow RLHF/RLVR workflow.
  Use when configuring PPO, GRPO, or DAPO training, rollout-actor placement
  (vLLM/SGLang + FSDP/Megatron), executable verifiers, or diagnosing reward hacking.
---

# verl Engineering Skill

## Core Mental Model
- **HybridFlow architecture**: separates the **single-controller** (driver orchestrating rollout → reward → advantage → policy/critic update) from **multi-controller** worker groups (`ActorRollout`, `Critic`, `RefPolicy`, `RewardModel`).
- **Colocated vs. Disaggregated**: colocating Actor (FSDP/Megatron) and Rollout (vLLM/SGLang) on the same GPUs maximizes hardware utilization via weight resharding + KV-cache sleep/wake.

## Key Primitives & Workflows
1. **Algorithm Selection**:
   - **GRPO / DAPO**: critic-free group-relative advantage over `rollout.n` samples per prompt; ideal for **RLVR** (math, code, RTL, SQL) with verifiable rewards.
   - **DAPO improvements**: clip-higher (`clip_ratio_high`), dynamic sampling (filter all-0 / all-1 reward groups), token-level policy gradient loss, and overlong reward shaping.
2. **Executable Verifier & Sandbox Decoupling**:
   - Decouple heavy external verifiers (e.g., VCS/Cocotb simulation, unit-test sandboxes) into async worker pools or HTTP/RPC services so GPU actor/rollout workers never idle on CPU simulation queues.
   - Normalize/clip rewards and log **both** raw pass rate and strict all-pass rate.
3. **Rollout & Training Sync**:
   - Tune `actor_rollout_ref.rollout.name` (`vllm` or `sglang`), `tensor_model_parallel_size`, `gpu_memory_utilization`, and `ppo_mini_batch_size` / `ppo_micro_batch_size_per_gpu`.

## Production Pitfalls
- **Reward hacking & OOD regression**: linear/partial rewards can grow on-policy while strict correctness or OOD generalization degrades. Always track held-out pass@k and failure modes alongside training reward.
- **Zero-variance groups**: if all `n` rollouts for a prompt score 0 or 1, GRPO advantage is 0 (wasted compute). Use dynamic filtering or difficulty curriculum.
- **KL / entropy collapse**: monitor `actor/entropy` and `actor/kl_loss`; if entropy drops precipitously, lower LR, adjust `kl_loss_coef`, or widen `clip_ratio_high`.

## Verification Checklist
- [ ] Verifier latency and timeout handling tested standalone before launching Ray cluster.
- [ ] Ray dashboard / logs confirm weight sync between FSDP/Megatron actor and vLLM/SGLang rollout.
- [ ] Track `reward/mean`, `val/pass@1`, `actor/entropy`, `response_length`, and `grad_norm` together.

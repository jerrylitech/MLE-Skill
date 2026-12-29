# MLE-Skill

Structured **Agent Skills** (`SKILL.md`) covering Machine Learning Engineering workflows across **Training**, **Inference**, and **Agent Harness**.

## Structure

```text
MLE-Skill/
├── README.md
└── skills/
    ├── training/
    │   ├── pytorch/SKILL.md
    │   ├── deepspeed/SKILL.md
    │   ├── megatron/SKILL.md
    │   ├── peft/SKILL.md
    │   ├── ms-swift/SKILL.md
    │   └── verl/SKILL.md
    ├── inference/
    │   ├── vllm/SKILL.md
    │   └── sglang/SKILL.md
    └── harness/
        ├── codex/SKILL.md
        └── claude-code/SKILL.md
```

## Skill Index

| Category | Skill | Name | Scope |
|---|---|---|---|
| **Training** | [PyTorch](skills/training/pytorch/SKILL.md) | `mle-pytorch` | DDP, FSDP2, AMP, `torch.compile`, memory & gradient debugging |
| **Training** | [DeepSpeed](skills/training/deepspeed/SKILL.md) | `mle-deepspeed` | ZeRO-1/2/3, CPU/NVMe offload, activation checkpointing, throughput tuning |
| **Training** | [Megatron](skills/training/megatron/SKILL.md) | `mle-megatron` | 3D/5D parallelism (TP/PP/DP/CP/EP), sequence parallelism, overlap |
| **Training** | [PEFT](skills/training/peft/SKILL.md) | `mle-peft` | LoRA, QLoRA, DoRA, target module selection, adapter merging |
| **Training** | [ms-swift](skills/training/ms-swift/SKILL.md) | `mle-ms-swift` | SFT, DPO, GRPO, multimodal & LoRA/full-param post-training CLI |
| **Training** | [verl](skills/training/verl/SKILL.md) | `mle-verl` | HybridFlow RLHF/RLVR, PPO/GRPO/DAPO, rollout-actor placement |
| **Inference** | [vLLM](skills/inference/vllm/SKILL.md) | `mle-vllm` | PagedAttention, continuous batching, prefix caching, TP/PP serving |
| **Inference** | [SGLang](skills/inference/sglang/SKILL.md) | `mle-sglang` | RadixAttention, constrained decoding, multi-turn agent & router serving |
| **Harness** | [Codex](skills/harness/codex/SKILL.md) | `mle-codex` | `AGENTS.md`, sandboxed execution, patch workflows, non-interactive CI runs |
| **Harness** | [Claude Code](skills/harness/claude-code/SKILL.md) | `mle-claude-code` | `CLAUDE.md`, hooks, subagents, MCP integration, headless automation |

## Usage as Agent Skills

Copy or symlink any skill directory into your workspace `.agents/skills/` or global `~/.gemini/config/skills/` (or `~/.claude/skills/`):

```bash
ln -s "$(pwd)/skills/training/verl" ~/.gemini/config/skills/mle-verl
```

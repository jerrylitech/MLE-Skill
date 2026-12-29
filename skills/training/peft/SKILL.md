---
name: mle-peft
description: >-
  Parameter-Efficient Fine-Tuning workflow with PEFT (LoRA, QLoRA, DoRA). Use
  when selecting target modules, tuning rank/alpha, configuring 4-bit NF4
  quantization, or merging adapters back into base weights for serving.
---

# PEFT Engineering Skill

## Core Mental Model
- **LoRA** freezes base weights $W_0$ and learns low-rank updates $\Delta W = \frac{\alpha}{r} B A$ ($B$ zero-initialized, $A$ Gaussian/Kaiming).
- **Effective learning rate scales with $\alpha / r$**: keep `lora_alpha = 2 * r` (or fix `rslora` scaling $\alpha / \sqrt{r}$ for higher ranks) so tuning `r` doesn't silently shift step size.
- **Coverage matters more than huge rank**: adapting all linear projections (`q, k, v, o, gate, up, down`) at `r=16` typically beats adapting only `q, v` at `r=64`.

## Key Primitives & Workflows
1. **Standard LoRA**:
   - `target_modules="all-linear"` (or explicit `["q_proj", "k_proj", "v_proj", "o_proj", "gate_proj", "up_proj", "down_proj"]`).
   - Use `lora_dropout=0.0` or `0.05` (0.0 unlocks Unsloth/fast-kernel paths).
2. **QLoRA (4-bit Base + BF16 Compute)**:
   - `BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4", bnb_4bit_use_double_quant=True, bnb_4bit_compute_dtype=torch.bfloat16)`.
   - Pair with `prepare_model_for_kbit_training` and gradient checkpointing.
3. **Embedding / LM Head Changes**:
   - If adding special tokens (e.g., tool-call tags), include `embed_tokens` and `lm_head` in `modules_to_save`, not just LoRA.
4. **Merge & Export**:
   - For inference: `model = peft_model.merge_and_unload()` in BF16/FP16 (never merge directly into 4-bit quantized weights—dequantize base first or serve adapter dynamically in vLLM/SGLang).

## Production Pitfalls
- **Forgetting `modules_to_save` after resizing embeddings**: new token embeddings stay randomly initialized or unfrozen inconsistently.
- **LoRA underfitting on knowledge-heavy SFT**: LoRA excels at format, style, tool-use, and RL alignment; if injecting large amounts of new domain syntax, test Full-Param SFT vs. LoRA on a held-out eval.
- **Dtype mismatch on merge**: merging BF16 LoRA into FP16 base introduces precision loss; match compute and export dtypes.

## Verification Checklist
- [ ] `model.print_trainable_parameters()` confirms expected trainable % and `modules_to_save`.
- [ ] Pre-merge and post-merge logits on a fixed prompt match within floating-point tolerance.
- [ ] Special tokens (`<|im_end|>`, tool tags) are properly included in loss masking.

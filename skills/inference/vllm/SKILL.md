---
name: mle-vllm
description: >-
  vLLM high-throughput LLM serving workflow. Use when configuring
  PagedAttention, continuous batching, Automatic Prefix Caching (APC),
  chunked prefill, tensor/pipeline parallelism, or tuning TTFT and ITL SLOs.
---

# vLLM Engineering Skill

## Core Mental Model
- **PagedAttention + Continuous Batching**: eliminates contiguous KV-cache fragmentation by paging KV blocks (`block_size`, e.g. 16/32) and scheduling requests at iteration granularity.
- **Two competing SLOs**:
  - **TTFT (Time To First Token)**: compute-bound prefill phase; hurt by head-of-line blocking from long prefills.
  - **ITL / TPOT (Inter-Token Latency)**: memory-bandwidth-bound decode phase; benefits from larger batch sizes up to the KV-cache/compute knee.

## Key Primitives & Workflows
1. **Memory & Batching Tuning**:
   - `--gpu-memory-utilization 0.90` (leave headroom for CUDA graphs and NCCL buffers).
   - `--max-model-len` & `--max-num-batched-tokens` & `--max-num-seqs`: bound worst-case KV pressure.
   - Enable `--enable-chunked-prefill` so long prefills don't stall active decode batches.
2. **Prefix Caching & Quantization**:
   - Enable `--enable-prefix-caching` for shared system prompts, RAG contexts, and multi-turn agents.
   - Use FP8 (`--quantization fp8`) on Hopper/Ada or AWQ/GPTQ when memory bandwidth is the bottleneck.
3. **Parallelism & Multi-Replica Routing**:
   - Scale `--tensor-parallel-size` within NVLink; scale horizontally with multiple replicas behind a KV-aware router when single-replica TP saturates.

## Production Pitfalls
- **KV cache preemption (`swapped` / `recomputed`)**: when `gpu_kv_cache_usage` hits 100%, requests preempt and spike tail TTFT/ITL. Monitor `vllm:num_preemptions_total` and cap `max-num-seqs`.
- **CUDA graph capture OOM**: high `--max-num-seqs` + `0.95` utilization can OOM during startup graph capture; lower utilization to `0.85–0.90` or adjust `max-num-seqs`.
- **Tokenizer / chat-template drift**: pin `--chat-template` or verify `/v1/chat/completions` matches training template exactly.

## Verification Checklist
- [ ] Benchmark with `vllm bench serve` under realistic prompt/output length distributions (not just fixed 512/128).
- [ ] Monitor Prometheus metrics: `time_to_first_token_seconds`, `time_per_output_token_seconds`, `prefix_cache_hit_rate`, `num_preemptions_total`.
- [ ] Verify structured outputs / tool-call parsers (`--enable-auto-tool-choice --tool-call-parser`) end-to-end.

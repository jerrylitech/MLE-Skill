---
name: mle-sglang
description: >-
  SGLang LLM serving and structured-generation workflow. Use when configuring
  RadixAttention prefix reuse, cache-aware routing, constrained JSON/regex
  decoding, or serving multi-turn agentic and rollout workloads.
---

# SGLang Engineering Skill

## Core Mental Model
- **RadixAttention**: stores KV cache in a **radix tree** (LRU-evicted) across requests, automatically sharing prefixes for multi-turn conversations, few-shot prompts, tree-of-thought branching, and agent loops.
- **Zero-overhead scheduling + Overlap**: CPU scheduler runs ahead of GPU execution so token sampling and radix tree lookup never stall GPU kernels.

## Key Primitives & Workflows
1. **Server Launch (`sglang.launch_server`)**:
   - Configure `--tp`, `--mem-fraction-static` (e.g., `0.85–0.90`), `--chunked-prefill-size`, and `--schedule-policy lpm` (Longest Prefix Match) to maximize radix cache hit rate.
2. **Multi-Replica Cache-Aware Router (`sglang_router`)**:
   - Route requests with matching prefixes to the worker already holding the radix subtree, falling back to load-balancing under skew.
3. **Constrained Decoding & Tool Calling**:
   - Use `xgrammar` / `outlines` backend (`--grammar-backend xgrammar`) for fast FSM-masked JSON schema or regex outputs without post-hoc retry loops.
4. **RL Rollout Integration**:
   - Expose `/update_weights_from_tensor` or `/flush_cache` + sleep/wake endpoints for colocated `verl` / GRPO rollout engines.

## Production Pitfalls
- **Cache thrashing under high concurrency**: if working set exceeds KV capacity, `lpm` scheduling helps; monitor cache hit rate and tune `--mem-fraction-static`.
- **Grammar compilation latency**: first-seen complex JSON schemas compile an FSM; warm up common schemas at startup.
- **Stale KV cache after weight updates**: always flush radix cache after loading new RL policy weights.

## Verification Checklist
- [ ] Verify `--schedule-policy lpm` improves TTFT on multi-turn or shared-prefix agent traces.
- [ ] Test constrained JSON / tool-call schemas for 100% parse validity without degrading reasoning quality.
- [ ] Check `/get_server_info` and Prometheus metrics for cache hit rate and queue depth.

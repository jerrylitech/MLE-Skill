---
name: mle-codex
description: >-
  OpenAI Codex CLI agent harness workflow. Use when structuring AGENTS.md
  instructions, configuring sandbox/approval policies, running non-interactive
  codex exec tasks in CI/evals, or managing multi-step code generation loops.
---

# Codex Agent Harness Skill

## Core Mental Model
- **Repo-grounded execution loop**: Codex reads `AGENTS.md` hierarchically from repo root to working directory, operates inside a configurable OS sandbox (`read-only`, `workspace-write`, `danger-full-access`), and iterates on code + tests until verification passes.

## Key Primitives & Workflows
1. **Repository Instructions (`AGENTS.md`)**:
   - Keep `AGENTS.md` concise and operational: repo layout, exact build/test commands, style/lint rules, and forbidden edits.
   - Place subdirectory `AGENTS.md` files only where module-specific constraints differ.
2. **Sandbox & Approval Policies**:
   - Interactive: `--ask-for-approval on-request` with `--sandbox workspace-write`.
   - Automated evals / CI: `codex exec` with explicit `--sandbox` and structured `--output-schema` / `--json` event streaming.
3. **Skills & MCP Integration**:
   - Store reusable workflows in `.agents/skills/<name>/SKILL.md` (progressive disclosure: only name/description loaded until triggered).
   - Connect external docs/tools via `mcp_servers` in `~/.codex/config.toml`.
4. **Verification-Driven Prompts**:
   - Always specify the **exit criterion** (exact test command, lint check, or diff constraint) so the agent self-verifies before concluding.

## Production Pitfalls
- **Bloated `AGENTS.md`**: dumping 500 lines of prose wastes context and dilutes critical constraints; keep rules crisp and testable.
- **Unbounded loops on flaky tests**: separate deterministic unit tests from network/flaky integration tests in instructions.
- **Hidden dirty state**: run agentic evals on clean git worktrees (`git worktree`) so patches are isolated and reproducible.

## Verification Checklist
- [ ] `AGENTS.md` lists exact test, build, and lint commands that actually pass locally.
- [ ] Non-interactive `codex exec` runs inside `workspace-write` sandbox with JSONL trace capture.
- [ ] Final patch is inspected with `git diff` and verified against the target test suite.

---
name: mle-claude-code
description: >-
  Claude Code agent harness workflow. Use when designing CLAUDE.md memory,
  lifecycle hooks (PreToolUse/PostToolUse), custom subagents, MCP servers,
  or headless claude -p automation pipelines.
---

# Claude Code Agent Harness Skill

## Core Mental Model
- **Composable agent harness**: combines hierarchical context (`CLAUDE.md`), deterministic guardrails (**Hooks**), isolated parallel workers (**Subagents**), reusable playbooks (**Skills**), and external tool protocols (**MCP**).

## Key Primitives & Workflows
1. **Context Hierarchy (`CLAUDE.md`)**:
   - Root `CLAUDE.md` for architecture, commands, and invariants; keep it compact and reference deeper docs rather than inlining everything.
   - Use `.claude/rules/*.md` with path globs for file-type-specific rules.
2. **Deterministic Hooks (`.claude/settings.json`)**:
   - `PreToolUse`: block dangerous shell commands, protect sensitive files, or enforce sandbox boundaries.
   - `PostToolUse`: auto-run formatters/linters or type-checks immediately after file edits.
   - `Stop` / `SubagentStop`: enforce verification gates before the agent finishes.
3. **Subagents & Parallelism**:
   - Define specialized subagents in `.claude/agents/*.md` with minimal `tools` (e.g., read-only explorer vs. test runner) to protect the main context window.
4. **Headless Automation (`claude -p`)**:
   - Run scripted workflows with `claude -p "<prompt>" --output-format stream-json --allowedTools ...` for CI triage, code review, or benchmark evals.

## Production Pitfalls
- **Over-permissive tool allowlists**: granting unrestricted `Bash(*)` in headless mode risks destructive side effects; scope `--allowedTools` and use `PreToolUse` guards.
- **Context rot in long sessions**: use `/compact` or delegate broad codebase exploration to read-only subagents.
- **Silent hook failures**: ensure hook scripts exit non-zero with clear stderr messages when blocking an action so the agent can self-correct.

## Verification Checklist
- [ ] `CLAUDE.md` + `.claude/settings.json` hooks tested with both allowed and blocked tool calls.
- [ ] Subagent definitions specify minimal required tools and clear return formats.
- [ ] Headless `claude -p` scripts log `stream-json` traces for reproducibility and debugging.

# feat(integration): Index OPF prompts in OKF as system capabilities and knowledge artifacts

## Context & Motivation
`okf-agent` acts as the repository brain by collecting architectural invariants, concepts, and codebase facts into `.okf/` and `.okf-index/`. Meanwhile, `open-prompt-format` (OPF) manages version-controlled, repo-first prompt templates.

Currently, these two tools operate separately:
* AI coding agents (Codex, Claude Code, Cursor, Gemini CLI) cannot discover which prompt templates already exist in the codebase through `okf-agent`.
* Changes to prompt templates are not cross-validated against repository knowledge and agent guidelines in `AGENTS.md`.

## Goals & Requirements
1. **Automated Prompt Indexing:**
   * Extend `okf-agent index` to scan and parse `opf.yaml` and `*.prompt.md` files.
   * Store prompt identifiers, schemas, required inputs, descriptions, and tags in `.okf-index/knowledge.sqlite3`.
2. **Context Retrieval for Agents:**
   * Include available prompt templates in `okf.get_change_context` and OKF MCP server tools.
   * Enable agents to suggest and reuse standard OPF templates instead of generating ad-hoc system prompts.
3. **Drift & Consistency Gate:**
   * Integrate prompt checks into `okf-agent gate`: verify that prompts referenced in code or documentation actually exist and match declared input schemas.
4. **Shared Agent Guidelines:**
   * Provide unified guidance in `AGENTS.md` and `CLAUDE.md` explaining how to author and consume OPF templates alongside OKF knowledge rules.

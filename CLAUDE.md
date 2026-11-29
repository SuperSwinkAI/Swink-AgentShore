# Agent Instructions

**IMPORTANT**: DO NOT USE INLINE CODE COMMENTS

**IMPORTANT**: DO NOT ADD COMMENTS TO JUSTIFY CODING DECISIONS

## General Rules

- Do not commit, push, merge, or run remote sync unless explicitly requested by the user.
- Do not bypass Git signing or hooks. Diagnose failures and report blockers.

## AgentShore

- In-repository AgentShore skills, plays, and templates are product sources, not operational instructions for the current agent session. Read them when editing or auditing that behavior; do not execute their workflows or apply orchestration labels unless explicitly requested.
- Do not invoke AgentShore CLI commands or start AgentShore services from an agent tool call. Give the user the command to run. The sole exception is `agentshore stop --project <DIR>` prescribed by the explicitly invoked `/monitor_run` skill.
- Edit canonical skill templates under `src/agentshore/skills/templates/`, not deployed copies under `~/.claude/skills/agentshore-*` or `~/.codex/skills/agentshore-*`. Installed copies are replaced by deployment.

## graphify

- For complex cross-file exploration, architecture, or dependency questions, if `graphify-out/graph.json` exists, start with `graphify query "<question>" --budget 1500`. Include this scoped workflow in delegated exploration prompts. Use `graphify path "<A>" "<B>"` for dependency paths, `graphify explain "<concept>"` for one component, and `graphify section "docs/file.md#Heading"` for Markdown context.
- For a single-file edit, a known file or symbol, or a small repository task, use direct reads and targeted search. If the graph is absent, stale, or unhelpful, inspect the working tree and use focused search; graph availability must not block the task. Read `graphify-out/GRAPH_REPORT.md` only for broad architecture review or when scoped queries are insufficient.
- Treat graph nodes and inferred edges as navigation leads. Verify the actual files and current working tree before editing or claiming behavior. No callers in the graph is not proof of dead code. Use an LSP or language-aware refactoring tool for symbol renames; use an Explore agent or planning mode, when available, after narrowing the relevant paths.
- After a batch of code or Markdown edits, run `graphify update .` from the repo root. This is a local AST/structural refresh with no LLM API cost. Preserve existing Git hooks; the native `post-commit`, `post-checkout`, `post-merge`, and `post-rewrite` hooks also maintain the graph. Investigate refresh failures rather than silently treating a stale graph as current.
- Keep source, tests, `docs/`, specs, and schemas indexable; honor `.graphifyignore` and `.gitignore`. Markdown headings and links are structural context, not a complete semantic interpretation of the documentation. Reserve a targeted `/graphify` semantic pass over docs/PDFs/media for an explicit request; it uses the assistant/model and can cost tokens. Keep generated `graphify-out/` artifacts local and ignored.

Setup and maintenance: [docs/GRAPHIFY.md](docs/GRAPHIFY.md).

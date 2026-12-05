# 1. One source per agent tool

Date: 2026-12-05. Status: accepted. Issue: #13 (part of #16).

## Context

Agent tools reached Claude Code through several channels at once:
- claude.ai connectors
- an untracked `~/.mcp.json`
- plugins
- vendored skills

Context7 and Exa each loaded twice, `/mcp` listed duplicates, and no channel was obviously
canonical. Connectors sync through the Anthropic account but tie the tool to one vendor's
clients.

## Decision

Each agent tool has exactly one source. Pick it in this order:

1. **A CLI plus an Agent Skills `SKILL.md`** from the tool's author. The skill is delivered by a
   chezmoi external (`.chezmoiexternal.toml`, `refreshPeriod = "168h"`) into
   `~/.agents/skills/<name>`, with a `dot_claude/skills/symlink_<name>` link. Prefer skills that
   invoke `@latest` so the CLI stays current without an install.
2. **The author's Claude Code plugin marketplace with `autoUpdate`**, when the tool needs hooks,
   agents or MCP that a skill cannot express.
3. **A claude.ai connector**, only for tools used outside coding, such as the Google connectors
   that Claude Cowork shares with the desktop app. Unused ones stay switched off rather than
   removed.

Every source auto-updates: chezmoi refreshes externals on `apply`, marketplaces through
`autoUpdate`, and connectors are hosted. There is no `~/.mcp.json`. A project that needs an MCP
server tracks its own `.mcp.json`.

Secrets a tool needs follow [ADR 0004](0004-secrets-from-bitwarden-at-init.md).

## Consequences

- Both machines get the same skills from `chezmoi apply`, and other agents (Codex, Cursor) can
  read `~/.agents/skills`.
- External skills update unreviewed, once a week at most. Pin a commit if one breaks.
- Revisit this decision if Claude Code gains native skill auto-update, or if a tool ships only
  as MCP.

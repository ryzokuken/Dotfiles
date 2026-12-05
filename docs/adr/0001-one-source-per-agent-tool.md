# 1. One source per agent tool

Date: 2026-12-05. Status: accepted. Issue: #13 (part of #16).

## Context

Agent tools reached Claude Code through several channels at once:
- claude.ai connectors
- an untracked `~/.mcp.json`
- plugins
- vendored skills

Context7 and Exa each loaded twice, `/mcp` listed duplicates, and no channel was obviously
canonical. Connectors sync through the Anthropic account but tie a tool to one vendor's
clients.

## Decision

Each agent tool has exactly one source. Pick it in this order:

1. **A CLI plus an Agent Skills skill** from the tool's author, installed globally with the
   skills CLI: `pnpx skills@latest add <source> --skill <name> -g -a claude-code zed -y`.
   - The canonical copy lives in `~/.agents/skills/<name>` (Zed's global directory, shared by
     the open-standard agents). Claude Code gets a symlink.
   - Prefer skills that invoke `@latest` so the CLI stays current without an install.
2. **The author's Claude Code plugin marketplace with `autoUpdate`**, when the tool needs hooks,
   agents or MCP that a skill cannot express.
3. **A claude.ai connector**, only for tools used outside coding, such as the Google connectors
   that Claude Cowork shares with the desktop app. Unused ones stay switched off rather than
   removed.

There is no `~/.mcp.json`. A project that needs an MCP server tracks its own `.mcp.json`.
Secrets a tool needs follow [ADR 0004](0004-secrets-from-bitwarden-at-init.md).

### Global skills across machines

The skills CLI keeps a global lock at `~/.agents/.skill-lock.json` with the source, path,
commit and folder hash of each skill.

- **Tracking:** this repo tracks the lock as `.skill-lock.json`, and chezmoi deploys a symlink
  to it. The CLI writes through symlinks (`realpath` in `src/lock/global.ts`), so each `add`,
  `update` or `remove` shows up as a git diff to commit.
- **Restoring:** `skills install` restores only project locks (vercel-labs/skills#683). Until
  that changes, `run_onchange_after_restore-global-skills.mjs` reinstalls missing locked skills
  on `chezmoi apply`. It fetches each source's latest commit, not the pinned one.
- **Updating:** run `pnpx skills@latest update -g -y` (`skills check -g` previews), then commit
  the lock diff. The CLI follows upstream path and branch changes, installs whole skill
  folders, and runs the skills.sh audit.

## Alternatives

- **chezmoi externals per `SKILL.md`:** refreshed automatically, but each external fetches one
  file from a hard-coded URL. They break on upstream path or branch renames, miss multi-file
  skills, and get no audit or `check`.
- **Third-party global managers** (reorx/skm, nanoxd/skl, skiletto, skillfold, leogriel): each
  has a declarative global manifest and lock, but all are young, single-maintainer projects.

## Consequences

- Both machines converge on the same skill set through `chezmoi apply`. Other agents can read
  `~/.agents/skills`.
- Updates are a manual, reviewable command, not a silent refresh.
- Tools moved off connectors (Context7, Exa) are no longer reachable from Claude Cowork or its
  scheduled tasks. This is accepted: both are developer tools. A Cowork need for one reopens the
  connector question for that tool alone, and so would an agent-agnostic integration such as
  Hermes.
- Revisit when `skills install -g` (#683) ships: drop the restore script. Also revisit if
  Claude Code gains native skill sync, or a tool ships only as MCP.

# 2. Context7 through the find-docs skill

Date: 2026-12-05. Status: accepted. Issue: #13.

## Context

Context7 had three sources: the claude.ai connector, `npx -y @upstash/context7-mcp` in
`~/.mcp.json`, and upstash's `find-docs` skill paired with the `ctx7` CLI. The requirement:
fetch docs for any library or CLI at a given version.

## Decision

Use upstash's `find-docs` skill (`skills/find-docs/SKILL.md` in upstash/context7, branch
`master`), installed globally with the skills CLI per [ADR 0001](0001-one-source-per-agent-tool.md).
Remove the connector and the MCP server.

- The skill runs `npx ctx7@latest library|docs`, so it needs no install and is always current.
- `--tag <version>` selects a library version.
- `ctx7 get-upgrade-guide` covers migrations.

It works without a key. `CONTEXT7_API_KEY` only raises rate limits. Add it through
[ADR 0004](0004-secrets-from-bitwarden-at-init.md) if limits bite.

## Alternatives

- **Connector or plugin:** both are the hosted MCP with the same backend and tools. They are
  vendor-specific and add tool schemas to every session.
- **MCP server through npx:** the same MCP, plus a local process per session.

## Consequences

Docs lookups run as Bash commands, which any agent can use. The skill text says `npx`, not
`pnpx`. That is acceptable, because it is upstream's file served verbatim.

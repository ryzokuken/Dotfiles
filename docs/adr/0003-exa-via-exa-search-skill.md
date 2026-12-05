# 3. Exa through the exa-search skill

Date: 2026-12-05. Status: accepted. Issue: #13.

## Context

Exa had two sources: the claude.ai connector and `exa-mcp-server` in `~/.mcp.json`. It made 64
calls between 2026-03 and 2026-12. The question was whether to keep Exa at all, given the
built-in WebSearch.

The same queries were run through both on 2026-12-05:

| Query | Exa | WebSearch |
|---|---|---|
| CSS anchor positioning support | MDN, web-features explorer, caniuse, all with current versions and dates | Blog posts with conflicting Baseline dates; a synthesized summary |
| Rajya Sabha results, Dec 2026 | Dated AIR, PTI, News18 and Amar Ujala reports, with full text | A Wikipedia-level summary from a US-only index |

Both returned results in a few seconds. Exa uses paid API credits; WebSearch is included.

## Decision

Keep Exa as the primary-source search, ahead of WebSearch in the lookup order. Use the official
`exa-search` skill (`skills/exa-search/SKILL.md` in exa-labs/agent-skills, branch `main`). It
calls `POST https://api.exa.ai/search` with curl and `x-api-key: $EXA_API_KEY`.

- Install it globally with the skills CLI per [ADR 0001](0001-one-source-per-agent-tool.md).
- The key comes from Bitwarden per [ADR 0004](0004-secrets-from-bitwarden-at-init.md).
- Remove the connector and the MCP server.

## Alternatives

- **Drop Exa:** WebSearch is weaker on primary and non-US sources.
- **Connector:** needs no key, but it is vendor-specific MCP.
- **Unofficial `exa-cli`:** a third-party package with few users.

## Consequences

Exa needs a key on every machine, which the bootstrap handles. Revisit if WebSearch gains
primary-source quality, or if Exa's pricing changes.

# Secrets and skill delivery for dotfiles

Research for #13, 2026-12-05. Question: how to deliver `EXA_API_KEY` to Claude Code on Windows
and Linux with no plaintext key in this public repo, and how to keep third-party agent skills up
to date. Every claim cites a primary source (numbers refer to Sources).

## Outcome

- **Secret store: Bitwarden, read only at `chezmoi init`.** This differs from the research
  recommendation below; see [Addendum](#addendum-why-bitwarden-at-init-over-age). The decision is
  [ADR 0004](../adr/0004-secrets-from-bitwarden-at-init.md).
- **Key location:** the `env` block of `~/.claude/settings.json`, written by
  `modify_settings.json`.
- **Skills:** first chezmoi externals; replaced the same day by the skills CLI with a tracked global lock (see [ADR 0001](../adr/0001-one-source-per-agent-tool.md)): externals fetch one hard-coded file and miss path changes and multi-file skills.
- **find-docs:** runs `npx ctx7@latest`, so it needs no install and no key.

## 1. Secret backends compared

| | chezmoi age (built-in) | `bw` + `bitwarden*` | `rbw` + `rbw*` | `bws` + `bitwardenSecrets` |
|---|---|---|---|---|
| Extra binary | none | `bw` | `rbw` | `bws` |
| winget | not needed | `Bitwarden.CLI` | none | `Bitwarden.BWS` |
| Arch | not needed | `extra/bitwarden-cli` | `extra/rbw` | AUR only |
| Unlock per apply | none after setup | yes unless `BW_SESSION` is set | agent caches for `lock_timeout` | none; the token is a secret |
| Windows | yes | yes | no (issue open since 2022) | yes |

- **age (built-in).** When no `age` binary is on `$PATH`, chezmoi uses its own age
  implementation [1][2].
  - Configured encryption in that mode cannot use passphrases, because chezmoi decrypts on
    every `diff`/`status` [1].
  - `chezmoi age encrypt --passphrase` and `chezmoi age-keygen` work without the binary [3][4].
  - Bootstrap, from the FAQ: commit a passphrase-encrypted `key.txt.age`, then decrypt it once
    per machine with a `run_onchange_before_` script [5]. In templates, read secrets with
    `include | decrypt` [6].
  - Windows has no default `.sh` interpreter, so the script needs `interpreters.sh` [7].
- **`bw`.** chezmoi needs `BW_SESSION`. Export it yourself, or set
  `bitwarden.unlock = "auto"` and chezmoi runs `bw unlock` when the variable is missing [8][9].
  chezmoi caches `bw` output within one run only [8].
- **`rbw`.** The function wraps `rbw get --raw` [10], and the agent caches the unlocked
  vault [11]. It has no Windows build: rbw#100 [12].
- **`bws`.** Needs a machine-account access token [8][13]. Secrets Manager has a Free plan [14],
  but the token is a long-lived plaintext credential on each machine.

## 2. Where Claude Code reads `EXA_API_KEY`

- **Settings `env`:** applies "no matter how `claude` was launched", and also to subprocesses
  such as Bash tool commands. It overrides inherited values [15][16].
- **Shell profile:** a GUI-launched desktop app does not source the shell profile.
- **Risks:**
  - The key is plaintext in `~/.claude/settings.json`, readable by local processes.
  - `chezmoi diff` prints it when it changes.
  - Keep it in user scope only.

## 3. Keeping skills up to date

- **`skills` CLI:** has `check` (read-only) and `update [-g] [-y]` [17][18]. Neither runs on its
  own, and the global lock has no content hash.
- **chezmoi externals:**
  - Types `file` or `archive` (`include`, `stripComponents`, `exact`), with `refreshPeriod`
    (default `0` = never) [19].
  - Without `-R`, `--refresh-externals` is `auto`: re-download once `refreshPeriod` has
    passed [20]. Freshness therefore follows how often `chezmoi apply` runs.
  - Upstream changes arrive unreviewed. Pin a commit or set `checksum.sha256` if that matters.
- **Repos, checked with `gh api` on 2026-12-05:**
  - upstash/context7 (branch `master`): `skills/find-docs` is a single `SKILL.md`.
  - exa-labs/agent-skills (branch `main`): `skills/exa-search` is a single `SKILL.md`.

## 4. Upstash find-docs

- Runs `npx ctx7@latest`, with no global install needed [21].
- Works without authentication. `CONTEXT7_API_KEY` or `ctx7 login` only raise rate
  limits [21][22].
- exa-search sends `x-api-key: $EXA_API_KEY` to `POST https://api.exa.ai/search` [23].

## Addendum: why Bitwarden-at-init over age

The research favoured age because it adds no binary. The owner already keeps every secret in
Bitwarden, and age would add a second root of trust: an age identity plus its own passphrase.

Reading the vault only in `.chezmoi.toml.tmpl` puts the unlock cost on `chezmoi init`, which
runs once per machine and again only on rotation:

- Init-time templates can call template functions [24].
- `chezmoi init` stores the value as local config data, so daily `apply`, `diff` and `status`
  never prompt.

Both options end with the same plaintext copy in `settings.json`, so age protected nothing
extra. The cost of this choice is the `bw` CLI and one `bw login` per machine: the desktop GUI
exposes no CLI.

## Sources

1. https://github.com/twpayne/chezmoi/blob/master/assets/chezmoi.io/docs/user-guide/encryption/age.md
2. https://github.com/twpayne/chezmoi/blob/master/assets/chezmoi.io/docs/reference/command-line-flags/global.md
3. https://github.com/twpayne/chezmoi/blob/master/internal/cmd/agecmd.go
4. https://github.com/twpayne/chezmoi/blob/master/internal/cmd/agekeygencmd.go
5. https://github.com/twpayne/chezmoi/blob/master/assets/chezmoi.io/docs/user-guide/frequently-asked-questions/encryption.md
6. https://github.com/twpayne/chezmoi/blob/master/assets/chezmoi.io/docs/reference/templates/functions/decrypt.md
7. https://github.com/twpayne/chezmoi/blob/master/assets/chezmoi.io/docs/reference/configuration-file/interpreters.md
8. https://github.com/twpayne/chezmoi/blob/master/assets/chezmoi.io/docs/user-guide/password-managers/bitwarden.md
9. https://github.com/twpayne/chezmoi/blob/master/assets/chezmoi.io/docs/reference/templates/bitwarden-functions/index.md
10. https://github.com/twpayne/chezmoi/blob/master/assets/chezmoi.io/docs/reference/templates/bitwarden-functions/rbw.md
11. https://github.com/doy/rbw/blob/main/README.md
12. https://github.com/doy/rbw/issues/100
13. https://github.com/twpayne/chezmoi/blob/master/assets/chezmoi.io/docs/reference/templates/bitwarden-functions/bitwardenSecrets.md
14. https://bitwarden.com/help/secrets-manager-plans/
15. https://code.claude.com/docs/en/env-vars.md
16. https://code.claude.com/docs/en/settings-reference.md
17. https://github.com/vercel-labs/skills/blob/main/README.md
18. https://github.com/vercel-labs/skills/blob/main/docs/commands.md
19. https://github.com/twpayne/chezmoi/blob/master/assets/chezmoi.io/docs/reference/special-files/chezmoiexternal-format.md
20. https://github.com/twpayne/chezmoi/blob/master/assets/chezmoi.io/docs/reference/command-line-flags/global.md
21. https://github.com/upstash/context7/blob/master/skills/find-docs/SKILL.md
22. https://github.com/upstash/context7/blob/master/docs/api-guide.mdx
23. https://github.com/exa-labs/agent-skills/blob/main/skills/exa-search/SKILL.md
24. https://www.chezmoi.io/reference/special-files/chezmoi-format-tmpl/

# 4. Secrets from Bitwarden at `chezmoi init`

Date: 2026-12-05. Status: accepted. Issue: #13.
Research: [secrets-and-skill-delivery](../research/secrets-and-skill-delivery.md).

## Context

Agent tools need API keys (first: `EXA_API_KEY`). This repo is public. The owner already keeps
every secret in Bitwarden, on both machines. Claude Code's Windows desktop app starts from the
GUI, so it never sources a shell profile.

## Decision

- **Store:** Bitwarden, the single source of secrets.
- **Read:** only `.chezmoi.toml.tmpl` reads the vault, with the `bitwarden` template function,
  and it stores each value as local config `[data]`. Normal templates read that data and never
  call Bitwarden, so `apply`, `diff` and `status` never prompt.
- **Deliver:** `dot_claude/modify_settings.json` writes each key into the `env` block of
  `~/.claude/settings.json` (it owns only those `env` keys). That covers every launch path and
  Bash tool subprocesses.
- **Bootstrap or rotate, per machine:**
  1. Install the `bw` CLI (winget `Bitwarden.CLI`, Arch `bitwarden-cli`). The desktop GUI
     exposes no CLI.
  2. Run `bw login` once.
  3. Run `export BW_SESSION="$(bw unlock --raw)"; chezmoi init`, then `chezmoi apply`.

## Alternatives

- **chezmoi built-in age:** needs no binary, but adds a second root of trust (an age identity
  and its passphrase), and the endpoint is still plaintext in `settings.json`.
- **`bitwarden.unlock = "auto"` in normal templates:** the modify template renders on every
  `status`, so every new shell would prompt for the master password.
- **rbw:** has no Windows build.
- **Bitwarden Secrets Manager (`bws`):** needs a plaintext access token on each machine.
- **`promptStringOnce` with a key pasted from the GUI:** needs no CLI, but involves manual
  copying.

## Consequences

- Plaintext copies remain in `~/.config/chezmoi/chezmoi.toml` and `~/.claude/settings.json`,
  both local, outside the repo, and readable by the user's processes.
- Rotation means updating the Bitwarden item and re-running the bootstrap line on each machine.

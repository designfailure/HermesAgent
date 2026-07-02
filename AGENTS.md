# HermesAgent

This repository is currently a stub (only this file and `README.md`). The actual
application is the **Hermes Agent** CLI from NousResearch, installed into the VM
(not committed to this repo) via:

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

## Cursor Cloud specific instructions

### What is installed / where
- The Hermes Agent CLI lives at `~/.hermes/hermes-agent` — a separate git clone of
  `github.com/NousResearch/hermes-agent` with a Python 3.11 `uv` venv. It is captured
  in the VM snapshot (already present on future sessions) and is **not** part of this repo.
- Runtime config/data live under `~/.hermes` (`.env`, `config.yaml`, `skills/`,
  `sessions/`, `logs/`, `SOUL.md`, ...).
- The launcher is `~/.local/bin/hermes`. `~/.local/bin` is often **not** on `PATH` in
  non-login shells — invoke it as `"$HOME/.local/bin/hermes"` (or prepend it to `PATH`).

### Running / inspecting (no credentials required)
- `hermes status` and `hermes doctor` — environment health.
- `hermes skills list`, `hermes tools`, `hermes model` — capabilities / model config.

### Running the agent (credential required)
- `hermes -z "PROMPT"` — one-shot; prints only the final response text.
- `hermes` / `hermes chat` — interactive TUI/REPL.

### Non-obvious gotchas
- **An inference-provider credential is required for any real agent run.** With none
  configured, `hermes -z` fails with `No inference provider configured`. Set an API key
  (e.g. `OPENROUTER_API_KEY`, `OPENAI_API_KEY`, or `ANTHROPIC_API_KEY`) in
  `~/.hermes/.env`, or log into the free Nous Portal with `hermes portal`. The default
  model is `anthropic/claude-opus-4.6`.
- **Do not run the interactive `hermes setup` wizard headlessly.** It reads from
  `/dev/tty`; under tmux/a TTY it launches an OAuth browser and blocks. Its
  bundled/automated Chromium is rejected by the Nous Portal Vercel bot-check
  ("Failed to verify your browser, Code 11"), so OAuth-via-automated-browser does not
  complete in this VM. Prefer setting an API key directly in `~/.hermes/.env`, or
  complete the `hermes portal` login manually from the Desktop pane. If you must run the
  installer non-interactively, pass `--skip-setup`.
- **Updates:** `"$HOME/.local/bin/hermes" update --yes --no-backup` (git pull + dep
  resync). This is already run by the startup update script; do not launch two updates
  concurrently (they deadlock on a lock).

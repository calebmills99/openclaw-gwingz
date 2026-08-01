---
summary: "Clone-to-first-reply quickstart for OpenClaw using a local Ollama model"
title: "OpenClaw Quickstart"
read_when:
  - You want the fastest path from clone to a first OpenClaw reply
  - You want to run OpenClaw with no cloud LLM API key
  - You hit a setup error and need the troubleshooting table
---

# OpenClaw Quickstart (Local Ollama, No API Key)

Welcome to the fast lane, sugar. This page gets you from a fresh checkout to a real assistant reply using a **local** model, so you owe no cloud provider a dime and no API key. Follow it top to bottom; you do not need to read the debrief first.

The whole show is: activate the right Node, install deps, get a local model, point OpenClaw at it, start the Gateway, and say hello. Every critical step lists the command, what it does, and the success signal to look for.

## 0. Prerequisites

You need a terminal, `git`, and this repository checked out. On the Cursor Cloud VM, `nvm`, Corepack, and (from the setup) Node 24, `zstd`, and Ollama are already present. On your own machine you need Node `>=22.19` (24 recommended) and the `pnpm` package manager; installing Ollama is covered below.

## 1. Activate Node 24 (do this in every non-interactive shell)

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
nvm use 24
```

- What it does: loads `nvm` and selects Node 24, jumping ahead of the Cursor Cloud daemon's older `node`.
- Success signal: `node --version` prints `v24.18.0` (any `v24.x` is fine).

Why it matters: the VM's default `node` is `v22.14.0` and exposes no `pnpm`. Skip this and later commands fail with wrong-version or `command not found` errors.

## 2. Enable Corepack (gives you the pinned pnpm)

```bash
corepack enable
```

- What it does: activates the `pnpm@11.2.2` pinned in `package.json`.
- Success signal: `pnpm --version` prints `11.2.2`.

## 3. Install dependencies

```bash
pnpm install --frozen-lockfile
```

- What it does: installs all workspace dependencies and runs lifecycle scripts (bundled-plugin postinstall, git hooks).
- Success signal: ends with `Done in <time> using pnpm v11.2.2`.

## 4. Install and verify Ollama

If Ollama is not already installed:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

- Note: the installer needs `zstd`. If it complains, install it first (`sudo apt-get install -y zstd`) and rerun.

Start the Ollama server (leave it running):

```bash
ollama serve > /tmp/ollama.log 2>&1 &
```

- Success signal: `curl http://127.0.0.1:11434/api/tags` returns JSON (a `models` array; empty is fine until step 5).

## 5. Get the `llama3.2:1b` model

```bash
ollama pull llama3.2:1b
```

- What it does: downloads a small (~1.3 GB) instruct model that runs comfortably on CPU.
- Success signal: `ollama list` shows `llama3.2:1b`.

## 6. Run OpenClaw setup

```bash
pnpm openclaw setup
```

- What it does: creates `~/.openclaw` with `openclaw.json`, a workspace, and SQLite state.
- Success signal: `Setup complete: config, workspace, and session directories are ready.`

## 7. Configure Ollama as a provider

Set the default model:

```bash
pnpm openclaw models set ollama/llama3.2:1b
```

- Success signal: `Default model: ollama/llama3.2:1b`.

Then register the provider so the runtime can actually reach Ollama. `models set` alone is not enough — you must add a `models.providers.ollama` block. Add this to `~/.openclaw/openclaw.json` (merge with existing keys):

```json
{
  "models": {
    "providers": {
      "ollama": {
        "baseUrl": "http://127.0.0.1:11434",
        "models": [{ "id": "llama3.2:1b", "name": "llama3.2:1b" }]
      }
    }
  }
}
```

- Success signal: `pnpm openclaw models list --provider ollama --plain` prints `ollama/llama3.2:1b`.

## 8. Start the Gateway

```bash
pnpm openclaw gateway --port 18789 --bind loopback --verbose
```

- What it does: starts the control plane on `127.0.0.1:18789`, loads bundled plugins (including `ollama`), and serves the Control UI.
- Success signal: log lines `[gateway] ready` and `agent model: ollama/llama3.2:1b`.
- Why `--bind loopback`: in a container the Gateway refuses to bind `auto` (`0.0.0.0`) without auth. Loopback is exempt and correct for same-VM access.

Leave this running and use a second terminal for the next steps.

## 9. Verify `/healthz`

```bash
curl http://127.0.0.1:18789/healthz
```

- Success signal: exactly `{"ok":true,"status":"live"}`.

## 10. Open the Control UI

```bash
pnpm openclaw dashboard --no-open
```

- What it does: prints the Control UI URL with the Gateway token carried in the URL fragment (`#token=...`).
- Success signal: a printed `Dashboard URL:` line. Open it in a browser on the same VM. The token in the fragment authenticates the browser automatically.
- Do not paste your real token into docs or chat. Treat the whole URL as a secret.

## 11. Send your first WebChat prompt

In the Control UI, find the message composer (labeled "Message Assistant") and send:

```text
Hello OpenClaw, please reply with a short greeting.
```

- Success signal: after roughly 10 to 40 seconds (the local model is small and CPU-bound), an assistant reply appears in the chat thread.

## Alternative: run a local CLI agent (no browser, no token)

```bash
pnpm openclaw agent --local --agent main \
  --message "Hello OpenClaw, please reply with a short greeting." \
  --thinking off --timeout 150
```

- What it does: runs the agent embedded in-process (no Gateway WebSocket, so no credentials needed).
- Success signal: reply text prints and the run ends with `stopReason=stop`.

## Stop and restart services

- Stop the Gateway: focus its terminal and press `Ctrl+C`.
- Restart the Gateway: rerun the step 8 command.
- Ollama runs in the background; find it with `pgrep -laf "ollama serve"` and stop a specific process by its PID if needed. Restart with the step 4 `ollama serve` command.

## Troubleshooting

| Symptom                                                         | Likely cause                                             | Fix                                                                                                  |
| --------------------------------------------------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `node` is `v22.14.0` or too old                                 | Daemon Node shadows `nvm` in a non-interactive shell     | Re-run the step 1 `nvm` snippet, then confirm `node --version`                                       |
| `pnpm: command not found`                                       | Corepack not enabled in this shell                       | Run `corepack enable` after selecting Node 24 (step 2)                                               |
| `corepack: command not found`                                   | You are on the daemon Node, which lacks Corepack         | Run the step 1 `nvm` snippet first; Corepack ships with Node 24                                      |
| `Unknown model: ollama/llama3.2:1b ...`                         | No `models.providers.ollama.models[]` entry              | Add the provider block from step 7 to `~/.openclaw/openclaw.json`                                    |
| Ollama calls fail / `connection refused` on `11434`             | Ollama server not running                                | Start it: `ollama serve > /tmp/ollama.log 2>&1 &`, then check `curl http://127.0.0.1:11434/api/tags` |
| `Refusing to bind gateway to auto without auth.`                | Container resolves `auto` to `0.0.0.0`, which needs auth | Start with `--bind loopback` (or pass `--token` / set `OPENCLAW_GATEWAY_TOKEN`)                      |
| Control UI shows an auth-required screen                        | Browser has no Gateway token                             | Open the tokenized URL from `pnpm openclaw dashboard --no-open` (token is in the `#` fragment)       |
| `gateway agent requires credentials before opening a websocket` | CLI Gateway path needs auth                              | Use `openclaw agent --local ...`, or pass `--token`, for a credential-free turn                      |

## Where to go next

- The full backstory and source citations: `docs/cursor-cloud/OPENCLAW_CURSOR_CLOUD_DEBRIEF.md`.
- The interactive five-lesson tour: `tutorials/openclaw_drag_school.ipynb`.
- Official docs: [docs.openclaw.ai](https://docs.openclaw.ai)

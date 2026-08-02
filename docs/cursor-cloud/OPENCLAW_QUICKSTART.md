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

You need a terminal, `git`, and this repository checked out. On the Cursor Cloud VM, `nvm`, Corepack, and (from the setup) Node 24, `zstd`, and Ollama are already present. On your own machine you need Node `>=22.19` (24 recommended) and the `pnpm` package manager. For the model, step 4 has two paths: **use an Ollama you already run** (Windows, macOS, or Linux — with your own models) or install one fresh. If you already have Ollama, you skip the install and the toy model entirely.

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

## 4. Point OpenClaw at Ollama

OpenClaw speaks Ollama's native API. Pick the path that matches your reality — most people who already run Ollama want **Path A**.

### Path A — you already have Ollama (Windows, macOS, or Linux)

Skip the install entirely. You only need two facts: **which model** and **which base URL**.

Confirm Ollama is up and list _your_ models:

```bash
ollama list
# or hit the API directly:
curl http://127.0.0.1:11434/api/tags
```

- Success signal: your installed models are listed. Note the exact name and tag (for example `qwen2.5:7b` or `llama3.1:8b`) — you register _that_ in step 7 instead of `llama3.2:1b`.

Now choose the base URL based on **where OpenClaw itself runs**:

- **OpenClaw on the same machine as Ollama** (for example, you run OpenClaw on your Windows box): use `http://127.0.0.1:11434`. Let the Ollama desktop app own the server — do **not** also launch `ollama serve` by hand (and do not run a second copy inside WSL). Extra instances fight over port `11434`, each with its own model store, so one shows up as an empty "phantom" server. One server, one model store.
- **OpenClaw on a different machine** (for example, OpenClaw in the Cursor Cloud VM while Ollama runs on your Windows box): the two hosts must reach each other, and the Windows Ollama must listen beyond loopback.
  - On Windows, make the **server** listen beyond loopback by setting `OLLAMA_HOST=0.0.0.0:11434` for the Ollama app/service, restart it, and allow inbound TCP `11434` through the firewall. Caution: `OLLAMA_HOST` also tells the `ollama` **CLI** where to connect, and `0.0.0.0` is a bind address, not a connect address — a global `0.0.0.0` value can make `ollama list` look empty even though your models are still on disk. Keep the CLI pointed at a real address (unset the global var, or run `OLLAMA_HOST=127.0.0.1:11434 ollama list`).
  - Ensure the OpenClaw host can actually route to the Windows box — same LAN, or a tunnel such as Tailscale/VPN. A cloud VM cannot reach a home Windows machine without one.
  - Use `http://<windows-host-or-ip>:11434` as the base URL. Native URL only — **never append `/v1`** (the OpenAI-compatible path breaks tool calling). Private and LAN hosts need no token.

Then skip step 5 (you already have models) and go to step 6.

### Path B — fresh install (Linux host, no Ollama yet)

The official one-liner has **two** hard requirements that stop it cold, so handle them _before_ you run it:

1. It extracts a `zstd`-compressed archive, so `zstd` must already be installed. Without it the script aborts with `This version requires zstd for extraction`.
2. It needs root/superuser (it uses `sudo` for a non-root user). Without `sudo` or root it aborts with `This script requires superuser permissions`.

```bash
sudo apt-get update && sudo apt-get install -y zstd   # Debian/Ubuntu; use your distro's package manager otherwise
curl -fsSL https://ollama.com/install.sh | sh
```

- Success signal: the installer prints `>>> Install complete.` and `ollama --version` prints a version (for example `ollama version is 0.32.5`).

Start the server yourself and leave it running (a container without `systemd` cannot auto-start it):

```bash
ollama serve > /tmp/ollama.log 2>&1 &
```

- Success signal: `curl http://127.0.0.1:11434/api/tags` returns JSON with a `models` array (empty until step 5).

## 5. Get a model (Path B only)

Path A users already have models — skip to step 6. On a fresh install, pull a small one:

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

Use **your** model name from `ollama list` (Path A) wherever the examples show `llama3.2:1b`. Substitute your exact tag, for example `ollama/qwen2.5:7b`.

Set the default model:

```bash
pnpm openclaw models set ollama/llama3.2:1b
```

- Success signal: `Default model: ollama/<your-model>`.

Then register the provider — `models set` alone is **not** enough. Add a `models.providers.ollama` block to `~/.openclaw/openclaw.json` (merge with existing keys), using the `baseUrl` you chose in step 4 and your model name(s):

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

- Remote/Windows Ollama (Path A, different machine): set `baseUrl` to `http://<windows-host-or-ip>:11434` — native URL, no `/v1`. Local/LAN hosts need no token.
- Success signal: `pnpm openclaw models list --provider ollama --plain` prints your model ref.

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

| Symptom                                                                          | Likely cause                                                                                                                   | Fix                                                                                                                                                                                                                             |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `node` is `v22.14.0` or too old                                                  | Daemon Node shadows `nvm` in a non-interactive shell                                                                           | Re-run the step 1 `nvm` snippet, then confirm `node --version`                                                                                                                                                                  |
| `pnpm: command not found`                                                        | Corepack not enabled in this shell                                                                                             | Run `corepack enable` after selecting Node 24 (step 2)                                                                                                                                                                          |
| `corepack: command not found`                                                    | You are on the daemon Node, which lacks Corepack                                                                               | Run the step 1 `nvm` snippet first; Corepack ships with Node 24                                                                                                                                                                 |
| `Unknown model: ollama/llama3.2:1b ...`                                          | No `models.providers.ollama.models[]` entry                                                                                    | Add the provider block from step 7 to `~/.openclaw/openclaw.json`                                                                                                                                                               |
| Ollama install aborts: `This version requires zstd for extraction`               | `zstd` missing before the installer ran                                                                                        | Install `zstd` (e.g. `sudo apt-get install -y zstd`), then rerun the install command                                                                                                                                            |
| Ollama install aborts: `This script requires superuser permissions`              | Installer needs root/sudo                                                                                                      | Run where `sudo` is available, or run the installer as root                                                                                                                                                                     |
| Ollama calls fail / `connection refused` on `11434`                              | Ollama server not running                                                                                                      | Start it: `ollama serve > /tmp/ollama.log 2>&1 &`, then check `curl http://127.0.0.1:11434/api/tags`                                                                                                                            |
| Remote/Windows Ollama unreachable from the OpenClaw host                         | Ollama bound to loopback only, firewall closed, or no network route                                                            | On Windows set `OLLAMA_HOST=0.0.0.0` and restart Ollama, open TCP `11434`, ensure same LAN or a tunnel; verify with `curl http://<host>:11434/api/tags`                                                                         |
| Model emits raw tool JSON / tool calls fail (remote Ollama)                      | `baseUrl` includes the `/v1` OpenAI-compatible path                                                                            | Use the native URL with no `/v1`, e.g. `http://<host>:11434`                                                                                                                                                                    |
| `ollama list` suddenly empty on Windows (models not gone)                        | `OLLAMA_HOST` set to `0.0.0.0`/a remote, so the CLI queries the wrong endpoint                                                 | Run `OLLAMA_HOST=127.0.0.1:11434 ollama list`; unset the global var and restart the Ollama app. Models still live in `%USERPROFILE%\.ollama\models`                                                                             |
| Phantom/duplicate Ollama server on Windows (server responds but shows no models) | A second instance (desktop tray app plus a manual `ollama serve`, or a WSL copy) holds the port with its own empty model store | Find extras with `Get-Process ollama*`; `Stop-Process` the phantom, close any stray `ollama serve` (WSL: `wsl -- pkill ollama`), unset `OLLAMA_HOST`/`OLLAMA_MODELS`, then restart the tray app so one server owns port `11434` |
| `Refusing to bind gateway to auto without auth.`                                 | Container resolves `auto` to `0.0.0.0`, which needs auth                                                                       | Start with `--bind loopback` (or pass `--token` / set `OPENCLAW_GATEWAY_TOKEN`)                                                                                                                                                 |
| Control UI shows an auth-required screen                                         | Browser has no Gateway token                                                                                                   | Open the tokenized URL from `pnpm openclaw dashboard --no-open` (token is in the `#` fragment)                                                                                                                                  |
| `gateway agent requires credentials before opening a websocket`                  | CLI Gateway path needs auth                                                                                                    | Use `openclaw agent --local ...`, or pass `--token`, for a credential-free turn                                                                                                                                                 |

## Where to go next

- The full backstory and source citations: `docs/cursor-cloud/OPENCLAW_CURSOR_CLOUD_DEBRIEF.md`.
- The interactive five-lesson tour: `tutorials/openclaw_drag_school.ipynb`.
- Official docs: [docs.openclaw.ai](https://docs.openclaw.ai)

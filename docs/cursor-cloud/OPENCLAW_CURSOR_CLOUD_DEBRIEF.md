---
summary: "Technical debrief of the OpenClaw Cursor Cloud dev environment setup"
title: "Cursor Cloud Debrief"
read_when:
  - You want to know exactly what the Cursor Cloud setup did and why
  - You are auditing repository vs machine-local changes from the setup work
  - You need the verified command list and architecture findings in one place
---

# OpenClaw Cursor Cloud Debrief

Honey, pull up a chair. This is the debrief — the "here is what happened backstage" report, not a tutorial. If you want the _do-it-yourself_ recipe, sashay over to `docs/cursor-cloud/OPENCLAW_QUICKSTART.md`. If you want it _interactive and fabulous_, open `tutorials/openclaw_drag_school.ipynb`. This document is the paper trail: what was built, what was changed, what was proven, and every landmine we stepped on so you don't have to.

Everything below was verified against the repository on branch `cursor/setup-dev-environment-b834`. When the older setup notes disagreed with the actual repo, the repo won. Discrepancies are called out at the end.

## Executive summary

The OpenClaw development environment is fully functional in the Cursor Cloud VM. A developer can lint, format, run targeted tests, build the TypeScript output, build the Control UI, launch the Gateway, and hold a real end-to-end conversation with a local model — with **no cloud LLM API key required**.

What is now functional and verified:

- Dependency install via `pnpm` (Node 24 through `nvm`, `pnpm@11.2.2` through Corepack).
- Local configuration, workspace, and SQLite state under `~/.openclaw` (created by `openclaw setup`).
- Lint (`oxlint`), format check (`oxfmt`), targeted Vitest run, TypeScript build, and Control UI build.
- The **Gateway** listening on `127.0.0.1:18789` with a passing `/healthz` probe.
- A local model served by **Ollama** (`llama3.2:1b`) and registered as an OpenClaw model provider.
- A real assistant reply through **WebChat** in the Control UI, plus an embedded `openclaw agent --local` turn.

The product itself is a self-hosted, single-user personal AI assistant. The Gateway is the control plane; the agent runtime is the performer; the model provider is where the actual thinking gets outsourced. State lives in SQLite on disk. There is no external database to run.

## Environment established

| Component          | Detail                                                                                                                         |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| Operating system   | Linux (Ubuntu "noble"), Cursor Cloud VM                                                                                        |
| Node requirement   | `>=22.19.0` per root `package.json` `engines.node` (Node 24 recommended by `README.md`)                                        |
| Installed Node     | `v24.18.0`, installed and selected through `nvm`                                                                               |
| Package manager    | `pnpm@11.2.2`, pinned in `package.json` `packageManager`, activated through Corepack                                           |
| `nvm`              | Preinstalled; used to install and select Node 24                                                                               |
| Corepack           | Ships with Node; used to activate the pinned `pnpm`                                                                            |
| `zstd`             | Installed with `apt-get` because the Ollama installer requires it for extraction                                               |
| Ollama             | `ollama` `0.32.5`, serving its native API on `127.0.0.1:11434`                                                                 |
| Local model        | `llama3.2:1b` (roughly 1.3 GB) pulled through `ollama pull`                                                                    |
| OpenClaw config    | `~/.openclaw/openclaw.json` written by `openclaw setup`                                                                        |
| OpenClaw workspace | `~/.openclaw/workspace` (agent working directory, skills)                                                                      |
| OpenClaw state     | SQLite under `~/.openclaw/state/openclaw.sqlite` and per-agent DBs under `~/.openclaw/agents/<id>/agent/openclaw-agent.sqlite` |

## Changes made

Two categories, and darlin' the distinction _matters_: repository changes travel with the code and land in a pull request; machine-local changes live only inside this VM's disk snapshot and never touch the repo.

### Repository changes (tracked, in the PR)

| File                                                 | Change                                                  | Why                                                                                                                                                                                                                                             |
| ---------------------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AGENTS.md`                                          | Added a `## Cursor Cloud specific instructions` section | Durable, non-obvious startup notes for future agents (Node/PATH handling, Gateway bind rule, tokenized dashboard, local Ollama, provider-model registration). `CLAUDE.md` is a symlink to `AGENTS.md`, so it inherits the change automatically. |
| `docs/cursor-cloud/OPENCLAW_CURSOR_CLOUD_DEBRIEF.md` | This debrief                                            | Records what the setup did and why.                                                                                                                                                                                                             |
| `docs/cursor-cloud/OPENCLAW_QUICKSTART.md`           | New quickstart                                          | A reproducible clone-to-first-reply path.                                                                                                                                                                                                       |
| `tutorials/openclaw_drag_school.ipynb`               | New notebook                                            | An interactive five-lesson introduction to the environment.                                                                                                                                                                                     |

The Cursor Cloud **update script** (the startup dependency-refresh command) was also set through the environment tooling. It is not a repository file; it is stored with the environment configuration. Its logic is:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
nvm use 24 > /dev/null 2>&1
corepack enable > /dev/null 2>&1
if [ -f package.json ]; then corepack pnpm install --frozen-lockfile; fi
```

### Machine-local changes (NOT in the repo)

These live in the VM and its snapshot only:

- `~/.bashrc` gained a block that prepends the `nvm` Node 24 `bin` directory to `PATH` for interactive login shells (so `node` resolves to 24 instead of the daemon's 22.14).
- Node 24 installed under `~/.nvm/versions/node/v24.18.0`.
- `zstd` and `ollama` installed at the system level; `llama3.2:1b` pulled into Ollama's model store.
- `~/.openclaw/` created and populated: `openclaw.json`, workspace, SQLite state, device identity, and a generated `gateway.auth.token`.

None of the `~/.openclaw` contents, the Ollama model data, or any token are committed. All example configuration in these docs uses placeholders.

## Verification performed

Every command below was run in this VM with Node 24 active. Success signals are the _actual_ outputs observed.

| Step               | Command                                                        | Success signal                                                                                          |
| ------------------ | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Dependency install | `pnpm install --frozen-lockfile`                               | `Done in <time> using pnpm v11.2.2`; lifecycle scripts (bundled-plugin postinstall, git hooks) finished |
| Setup              | `pnpm openclaw setup`                                          | `Setup complete: config, workspace, and session directories are ready.`                                 |
| Lint               | `pnpm exec oxlint extensions/ollama/src`                       | No diagnostics; clean exit                                                                              |
| Format             | `pnpm exec oxfmt --check --threads=1 <files>`                  | `All matched files use the correct format.`                                                             |
| Targeted test      | `pnpm test extensions/ollama/src/discovery-shared.test.ts`     | `Test Files 1 passed (1)` / `Tests 45 passed (45)`                                                      |
| Build              | `pnpm build` (also triggered during `setup`)                   | TypeScript `dist/` produced; bundled plugin assets built                                                |
| UI build           | `pnpm ui:build`                                                | Vite reports `✓ built`; assets written to `dist/control-ui`                                             |
| Gateway launch     | `pnpm openclaw gateway --port 18789 --bind loopback --verbose` | `[gateway] ready`; `agent model: ollama/llama3.2:1b`                                                    |
| Health probe       | `curl http://127.0.0.1:18789/healthz`                          | `{"ok":true,"status":"live"}`                                                                           |
| Dashboard          | `pnpm openclaw dashboard --no-open`                            | Prints a Control UI URL (token carried in the URL fragment)                                             |
| WebChat            | Browser → Control UI → send a prompt                           | Assistant reply rendered in the chat thread                                                             |
| Local agent        | `pnpm openclaw agent --local --agent main --message "..."`     | Reply text printed; `run ... ended with stopReason=stop`                                                |

## Architecture discoveries

This is where the setup earned its keep. These behaviors are real, sourced from the current checkout, and they _will_ trip you up if you don't know them.

### Gateway authentication behavior

The Gateway is a WebSocket + HTTP control plane. WebSocket clients (the Control UI, the CLI's Gateway path) authenticate with a token or password. The authorization surface lives in `src/gateway/auth.ts` (see `authorizeWsControlUiGatewayConnect`), wired through `src/gateway/server/ws-connection/auth-context.ts`. A missing or mismatched token is rejected with reasons like `token_missing` / `token_mismatch`.

### Loopback vs `--bind auto`

Bind-mode resolution lives in `src/gateway/net.ts` (`resolveGatewayBindHost`). Inside a container, `auto` resolves to `0.0.0.0` so host port-forwarding works. But `src/cli/gateway-cli/run.ts` refuses to bind to a non-loopback host without auth, printing:

```text
Refusing to bind gateway to auto without auth.
```

In this VM the fix is `--bind loopback` (binds `127.0.0.1`, which is exempt from that guard) or supplying `--token` / `OPENCLAW_GATEWAY_TOKEN`. Loopback is correct here because the browser and CLI live on the same VM.

### Local agent execution vs Gateway WebSocket execution

`openclaw agent` is registered in `src/cli/program/register.agent-turn.ts` and implemented in `src/commands/agent-via-gateway.ts`. There are two execution paths:

- Default: calls the Gateway `agent` RPC over a WebSocket. This opens an authenticated socket, so it needs credentials. Without them you get, verbatim, `gateway agent requires credentials before opening a websocket` (built in `src/gateway/call.ts`).
- `--local`: loads and runs the embedded agent in-process through `runEmbeddedAgent` (`src/agents/embedded-agent-runner/run.ts`). No socket, no Gateway credentials required.

You must also select a session; otherwise you get `No target session selected. Use --agent <id>, ...`. Passing `--agent main` satisfies it.

### Model default configuration

`openclaw models set <model>` (in `src/cli/models-cli.ts`, logic in `src/commands/models/shared.ts`) writes the default under `agents.defaults.model.primary` and ensures an entry exists in `agents.defaults.models`. That names the _default_, but it does **not** by itself teach the runtime how to reach the provider.

### `models.providers.ollama`

Here is the gotcha that eats an afternoon. The runtime resolves a ref like `ollama/llama3.2:1b` in `src/agents/embedded-agent-runner/model.ts`. If there is no matching entry under `models.providers.ollama.models[]`, it throws a `FailoverError` (`src/agents/failover-error.ts`) whose message is literally:

```text
Unknown model: ollama/llama3.2:1b ... no matching models.providers["ollama"].models[] entry.
Add { "id": "llama3.2:1b", "name": "llama3.2:1b" } to models.providers["ollama"].models[] ...
```

So the working configuration needs _both_ a default and a provider block. The provider block used here:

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

The Ollama extension reads that `baseUrl` in `extensions/ollama/src/provider-base-url.ts` and talks native Ollama at `POST {baseUrl}/api/chat` (`extensions/ollama/src/stream.ts`). The code default base URL is `http://127.0.0.1:11434` (`extensions/ollama/src/defaults.ts`).

### SQLite state

OpenClaw is SQLite-first. The shared state DB path is resolved in `src/state/openclaw-state-db.paths.ts` to `{stateDir}/state/openclaw.sqlite`; per-agent DBs resolve in `src/state/openclaw-agent-db.paths.ts` to `{stateDir}/agents/<agentId>/agent/openclaw-agent.sqlite`. `stateDir` defaults to `~/.openclaw` (`src/config/paths.ts`, overridable with `OPENCLAW_STATE_DIR`). There is no separate database service to start.

### Control UI token behavior

`openclaw dashboard` (`src/commands/dashboard.ts`) builds the Control UI URL and, when a token exists, appends it as a URL **fragment** (`#token=...`) rather than a query string, to keep it out of server logs. The Control UI reads the fragment first, then persists the token to `localStorage` (`ui/src/ui/app-settings.ts`), and sends it on the WebSocket connect handshake. Net effect: even on loopback, the browser needs the token, and the tokenized dashboard URL is how it gets it.

## Cursor Cloud gotchas

The VM itself has opinions. These are the ones that matter:

- `/exec-daemon/node` shadows `nvm`. The Cursor Cloud daemon injects `/exec-daemon` near the front of `PATH` at command time, and it ships its own `node`. For non-interactive shells (the ones tools spawn), `node` resolves to that daemon copy, _ahead_ of the `nvm` Node 24.
- That daemon Node is `v22.14.0` — below the project's `>=22.19.0` requirement.
- The daemon exposes only `node`, not `corepack` or `pnpm`. So a naive `pnpm install` in a fresh non-interactive shell fails with `command not found`.
- Interactive vs non-interactive shells differ. A login shell sources `~/.bashrc` (which now prepends the Node 24 `bin`), so `node --version` reads `v24.18.0` interactively. A non-interactive tool shell does not source `~/.bashrc`, so it falls back to the daemon Node.
- The required `nvm` initialization snippet for any non-interactive command is:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
nvm use 24
```

- Ollama's installer needs `zstd` to extract its release archive; without it the install aborts with a zstd hint.
- `CLAUDE.md` is a symlink to `AGENTS.md`. Edit `AGENTS.md` only; the symlink carries the change.

## Current machine state

Left running (so a follow-up session can continue immediately):

- The **Gateway** on `127.0.0.1:18789` (started in a `tmux` session).
- **Ollama** serving on `127.0.0.1:11434` (started in a `tmux` session) with `llama3.2:1b` available.

Ephemeral to this Cursor Cloud VM (present because of the snapshot, not the repo):

- Node 24 under `~/.nvm`, the `~/.bashrc` PATH block, `zstd`, Ollama and its model store, and everything under `~/.openclaw` (including the generated Gateway token).
- Any running processes and `tmux` sessions; a fresh pod starts cold and re-runs the update script.

## Follow-up work

### Repository actions

- Merge the pull request so the `AGENTS.md` notes and this learning kit persist for future agents.

### Optional cloud-provider configuration

- To use a hosted model (OpenAI, Anthropic, Google, and friends), add the provider API key through the Cursor Secrets panel, then set the default with `openclaw models set <provider>/<model>` and add the matching `models.providers.<provider>` block. Not required for the local Ollama path.

### Future developer-experience improvements

- Consider a repo-tracked helper (or documented one-liner) that guarantees Node 24 selection in non-interactive shells, so no one relies on remembering the `nvm` snippet.
- Consider pinning a small default local model in docs for reproducible offline demos.

## What we know works

- Node 24 through `nvm`, `pnpm@11.2.2` through Corepack.
- `pnpm install --frozen-lockfile` completes cleanly.
- `pnpm openclaw setup` creates `~/.openclaw` config, workspace, and SQLite state.
- `oxlint`, `oxfmt --check`, and a targeted Vitest run pass.
- `pnpm build` and `pnpm ui:build` produce `dist/` and `dist/control-ui`.
- Gateway starts with `--bind loopback` and answers `/healthz` with `{"ok":true,"status":"live"}`.
- Ollama serves `llama3.2:1b`; registering it under `models.providers.ollama` makes it reachable.
- WebChat returns a real assistant reply; `openclaw agent --local` returns a reply without Gateway credentials.

# X-Ray monitor — behind the curtain

`orcon xray` (alias `orcon monitor`) answers "what is actually running on this rig?"
in one categorized view. The same snapshot powers the `serve` dashboard's X-Ray panel
(auto-refresh every 5 seconds) and `GET /api/xray`.

## What it shows

- **RAM** — total / resident / estimated available for new models / swap, with a usage bar.
- **LLM runtime** — Ollama (+ its `llama-server`s) with listening ports, Magnitude,
  LM Studio, llama.cpp-style servers, etc.
- **Agent runtime** — Hermes and OpenClaw gateways/processes.
- **Rig apps** — this workspace's own daemons: MCPrs, DotDNA, C0fi, Forge, FileMap, Pythia.
- **Local servers** — Node/bun `server.js` style servers, labeled with their working
  directory (e.g. `server.js (training-platform)`) and listening ports.
- **This app / This rig** — OpenCode's own processes (so you can see what the harness
  itself costs) and OrCon itself.
- **Loaded LLM models** — name, endpoint, size.
- **Endpoints** — health per configured rig endpoint.
- **Launch agents (user)** — running / loaded / not-loaded, with PID or last exit code,
  including installed-but-unloaded agents (e.g. a retired guard shows as `not loaded`).
- **Cron** — your crontab entries verbatim.

Every process row shows RSS, %CPU, PID, start time, and listening ports. Matching uses
the full command line (macOS `comm` alone is just the binary path — `server.js` only
appears in args), and server working directories are resolved for `server.js` processes.

## Read-only by design

X-Ray observes via `ps`, `lsof`, `launchctl`, and `crontab` — it never signals, kills,
or unloads anything. Through `serve` it sits behind the same loopback/token rules as
the rest of the API. Use `orcon doctor` for verdicts (RAM fit, endpoint health) and
X-Ray for the raw picture behind them.

Back to [[Home]].

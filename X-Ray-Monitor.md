# X-Ray monitor — behind the curtain

`orconx xray` (alias `orconx monitor`) answers "what is actually running on this rig?"
in one categorized view. The same snapshot powers the `serve` dashboard's X-Ray panel
(auto-refresh every 5 seconds) and `GET /api/xray`.

## What it shows

Dots are consistent everywhere (ribbon, X-Ray dashboard + terminal): **green = active**
(endpoint up, model loaded, process running, agent running), **grey = inactive**
(loaded-but-not-running or not-loaded agent, no model). Everything processes-side in
X-Ray is running by definition, so process rows are green; saved chat sessions in the
Memory panel are grey records, not live processes.

- **RAM** — total / resident / estimated available for new models / swap, with a usage bar.
- **LLM runtime** — Ollama (+ its `llama-server`s) with listening ports, Magnitude,
  LM Studio, llama.cpp-style servers, etc.
- **Agent runtime** — Hermes and OpenClaw gateways/processes.
- **Rig apps** — this workspace's own daemons: MCPrs, DotDNA, C0fi, Forge, FileMap, Pythia.
- **Local servers** — Node/bun `server.js` style servers, labeled with their working
  directory (e.g. `server.js (training-platform)`) and listening ports.
- **This app / This rig** — OpenCode's own processes (so you can see what the harness
  itself costs) and OrConX itself.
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
the rest of the API. Use `orconx doctor` for verdicts (RAM fit, endpoint health) and
X-Ray for the raw picture behind them.

## ⓘ Info buttons + direct stop controls

Every process group and launch agent has an **ⓘ button**: what the thing is, its exact
command line, PID/ports, and **how to end it safely** — Unload for loaded LLM models,
Stop/Start for launchd agents (Hermes/OpenClaw gateways, MCPrs daemon,
training-platform server…), quit-the-app guidance for runtimes OrCon doesn't manage
(Magnitude, OpenCode itself). Where it's safe, the info panel offers the action directly
(Stop agent / Start agent / Unload buttons); the same actions exist in the terminal as
`orconx unload [-m MODEL]` and `orconx agent stop|start <LABEL>`, and via
`POST /api/agent` / `POST /api/unload`. Merely viewing X-Ray never signals anything —
only those explicit buttons/commands act, one item at a time, allowlisted to agents
X-Ray actually found. Start also works for installed-but-unloaded agents.

## Detailed Report button (and chat context)

Asking the chat model for “a detailed xray report” without context reliably produces a
*medical* X-ray template — the model has no idea you mean this rig. Two grounded paths:

- **Detailed Report** (dashboard button, `orconx report`, `GET /api/report`): a
  deterministic Markdown report generated from the live snapshot itself — summary,
  endpoints, loaded models, every process with its what/stop guidance, launch agents,
  cron, bank counts. No LLM involved, so it can't wander off into patient templates.
  **Save report to memory** (`orconx report --save`, `POST /api/report/save`) writes it to
  `memory/reports/xray-<timestamp>.md` and banks a compact task entry pointing at it.
- **X-Ray context in chat**: the dashboard checkbox (on by default) and CLI
  `--xray-context` attach a compact snapshot as a system message, so questions like
  “summarise my xray” are answered from your actual RAM/models/agents.

Back to [[Home]].

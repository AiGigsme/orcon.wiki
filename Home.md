# OrConX — X-Ray Vision for Your Local AI Rig

**X-ray vision for your local AI rig (formerly OrCon — same tool, sharper name). A portable admin tool for any rig: any Ollama install, or any OpenAI-compatible local LLM endpoint** (LM Studio, llama.cpp server, vLLM, hosted APIs). One Rust binary, almost no dependencies (`serde` + `serde_json`; stdlib TCP for HTTP) — build it anywhere, copy the binary anywhere.

Detect your rig, see its health honestly, and chat with whatever models it finds — from the terminal, or from its own localhost dashboard.

OrConX succeeds the ad-hoc Python stack that used to live in `~/tools` (capability probing, KB/memory files, permission ledger, schedulers). What was folded in, retired, or broken is audited in `docs/AUDIT.md` in the repo.

## Commands

| Command | What it does |
|---|---|
| `orconx init [--force]` | Probe candidate endpoints, write `~/.orconx/config.json`, pick a default model |
| `orconx doctor [--tools-dir DIR] [--fit GB]` | PASS/WARN/FAIL: config, endpoints, models, loaded models, **RAM headroom** (`--fit 24` = will a 24GB model fit right now?), serve port, memory bank, + legacy `~/tools` audit. Exit 1 on any FAIL. Warn-only — doctor never kills anything |
| `orconx models [--endpoint NAME]` | List models across reachable endpoints |
| `orconx status` | Compact health + model summary |
| `orconx chat [-m MODEL] [--endpoint NAME] [--session NAME] [--ephemeral] [--xray-context] [PROMPT...]` | One-shot with a prompt, else REPL (`/help /models /model /system /clear /exit`); history persists by default (`default` session) — `--ephemeral` opts out; `--xray-context` attaches a compact live X-Ray snapshot so the model answers about this rig (not medical X-rays) |
| `orconx unload [-m MODEL] [--endpoint NAME]` | Unload a model from memory now (Ollama `keep_alive: 0`); no model = unload every loaded model on the endpoint. Dashboard: Unload button + per-model Unload in X-Ray's loaded list |
| `orconx log-task <TITLE> [--request R] [--result B]... [--action A]... [--link U]... [--build B]...` / `orconx tasks [QUERY]` / `orconx task <N>` | Task-oriented memory: small bullet entries (request/results/actions/links/builds) for rebuilds — auto-distilled from persisted chats, or logged by hand |
| `orconx remember <TEXT...>` / `orconx recall [QUERY...]` / `orconx sessions` | Portable memory bank: store facts, search facts+sessions, list saved sessions |
| `orconx archive create [--label L]` / `list` / `restore <ID> [--to DIR]` | Snapshot the whole memory bank and restore it later (safety archive auto-created on restore into the live bank) |
| `orconx tools [scan\|analyze\|launch\|kb\|level\|mcprs …]` | Rig tools registry: Forge/FileMap/MCPrs/DotDNA/C0fi discovery + status (✓ installed / ✗ not installed with GitHub link), FileMap scan/analyze passthrough, GUI launch, legacy kb/level passthrough — see [[Tools]] |
| `orconx xray` (alias `monitor`) | Behind-the-curtain monitor: categorized processes (LLM runtimes, Hermes/OpenClaw, rig apps, local servers + ports), RAM, launch agents, cron |
| `orconx report [--save]` | Print a **detailed X-Ray report** — deterministic Markdown from the live snapshot (no LLM guessing; “xray” always means this rig). `--save` stores it in the memory bank (`reports/` + task entry). Dashboard: **Detailed Report** button |
| `orconx serve [--host H] [--port N]` | **Chat-first dashboard:** a simple sticky ribbon up top — green dot + endpoint name (or none), green dot + loaded model name (or none), `RAM N% used`, and a **Dashboard ▾** toggle — then Chat (model dropdown, Load/Unload buttons, persistent sessions). Everything else is rolled up in the Dashboard expander: rig details, quick-start, live X-Ray panel (ⓘ info + direct Stop/Unload per item), Memory bank panel (Archive/Restore), Tools panel (status + FileMap scan/analyze + launch). API on `127.0.0.1:8788`: `GET /api/status`, `GET /api/models`, `GET /api/xray`, `GET /api/memory`, `GET /api/tools`, `POST /api/load`, `POST /api/unload`, `POST /api/remember`, `POST /api/recall`, `POST /api/archive/create`, `POST /api/archive/restore`, `POST /api/tools/run`, `POST /api/tools/launch`, `POST /api/chat`, `GET /api/report`, `POST /api/report/save`, `GET /healthz`. Thread per connection — cold model loads don't freeze the page; ribbon refreshes every 5s |

## Start here

- [[Getting-Started]] — build, `init`, first chat, config file
- [[Architecture-and-Security]] — how it talks to endpoints, security model, config/env reference
- [[Memory-Bank]] — persistent chat sessions + facts that survive restarts, portable via `ORCON_HOME`
- [[X-Ray-Monitor]]
- [[Tools]] — see everything running on the rig: LLM instances, agent runtimes, ports, agents, cron
- [[Troubleshooting]] — doctor FAILs, port/auth/https issues

Source and canonical description: https://github.com/AiGigsme/orconx (README.md, docs/AUDIT.md)

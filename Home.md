# OrCon — Orchestrator Constructor

**A portable admin tool for any rig: any Ollama install, or any OpenAI-compatible local LLM endpoint** (LM Studio, llama.cpp server, vLLM, hosted APIs). One Rust binary, almost no dependencies (`serde` + `serde_json`; stdlib TCP for HTTP) — build it anywhere, copy the binary anywhere.

Detect your rig, see its health honestly, and chat with whatever models it finds — from the terminal, or from its own localhost dashboard.

OrCon succeeds the ad-hoc Python stack that used to live in `~/tools` (capability probing, KB/memory files, permission ledger, schedulers). What was folded in, retired, or broken is audited in `docs/AUDIT.md` in the repo.

## Commands

| Command | What it does |
|---|---|
| `orcon init [--force]` | Probe candidate endpoints, write `~/.orcon/config.json`, pick a default model |
| `orcon doctor [--tools-dir DIR] [--fit GB]` | PASS/WARN/FAIL: config, endpoints, models, loaded models, **RAM headroom** (`--fit 24` = will a 24GB model fit right now?), serve port, memory bank, + legacy `~/tools` audit. Exit 1 on any FAIL. Warn-only — doctor never kills anything |
| `orcon models [--endpoint NAME]` | List models across reachable endpoints |
| `orcon status` | Compact health + model summary |
| `orcon chat [-m MODEL] [--endpoint NAME] [--session NAME] [--ephemeral] [PROMPT...]` | One-shot with a prompt, else REPL (`/help /models /model /system /clear /exit`); history persists by default (`default` session) — `--ephemeral` opts out |
| `orcon unload [-m MODEL] [--endpoint NAME]` | Unload a model from memory now (Ollama `keep_alive: 0`); no model = unload every loaded model on the endpoint. Dashboard: Unload button + per-model Unload in X-Ray's loaded list |
| `orcon log-task <TITLE> [--request R] [--result B]... [--action A]... [--link U]... [--build B]...` / `orcon tasks [QUERY]` / `orcon task <N>` | Task-oriented memory: small bullet entries (request/results/actions/links/builds) for rebuilds — auto-distilled from persisted chats, or logged by hand |
| `orcon remember <TEXT...>` / `orcon recall [QUERY...]` / `orcon sessions` | Portable memory bank: store facts, search facts+sessions, list saved sessions |
| `orcon xray` (alias `monitor`) | Behind-the-curtain monitor: categorized processes (LLM runtimes, Hermes/OpenClaw, rig apps, local servers + ports), RAM, launch agents, cron |
| `orcon serve [--host H] [--port N]` | **Chat-first dashboard** under a sticky status ribbon (endpoint dot, loaded-model green dot, RAM available, memory task/fact/session counts — **Details ▾ expands** endpoint/RAM/top-resident/bank details in place), then Chat (model dropdown, Load/Unload buttons, persistent sessions), live X-Ray panel (per-model Unload), Memory bank panel. API on `127.0.0.1:8788`: `GET /api/status`, `GET /api/models`, `GET /api/xray`, `GET /api/memory`, `POST /api/load`, `POST /api/unload`, `POST /api/remember`, `POST /api/recall`, `POST /api/chat`, `GET /healthz`. Thread per connection — cold model loads don't freeze the page; ribbon refreshes every 5s |

## Start here

- [[Getting-Started]] — build, `init`, first chat, config file
- [[Architecture-and-Security]] — how it talks to endpoints, security model, config/env reference
- [[Memory-Bank]] — persistent chat sessions + facts that survive restarts, portable via `ORCON_HOME`
- [[X-Ray-Monitor]] — see everything running on the rig: LLM instances, agent runtimes, ports, agents, cron
- [[Troubleshooting]] — doctor FAILs, port/auth/https issues

Source and canonical description: https://github.com/AiGigsme/orcon (README.md, docs/AUDIT.md)

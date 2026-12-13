# Architecture and security

## Modules (`src/`)

| Module | Role |
|---|---|
| `main.rs` | CLI parsing and commands: `init`, `doctor`, `models`, `status`, `chat` (REPL + one-shot), `serve` |
| `config.rs` | Rig config: endpoints, defaults, model picking (embeddings excluded; coder/chat families preferred) |
| `rig.rs` | Endpoint clients behind one facade — Ollama native (`/api/version`, `/api/tags`, `/api/ps`, `/api/chat`) and OpenAI-compatible (`/v1/models`, `/v1/chat/completions`) |
| `http.rs` | Minimal HTTP client: plain-http over std TCP; `https` via the system `curl` binary when present |
| `server.rs` | Single-threaded stdlib HTTP admin server: dashboard at `/`, `/api/status`, `/api/models`, `POST /api/chat`, `/healthz` |
| `doctor.rs` | Rig health checks + read-only audit of the legacy `~/tools` stack state files |

## Talking to endpoints

- Plain-`http` endpoints (the local-rig case) are spoken to directly over std TCP — no TLS stack is linked.
- `https` endpoints (hosted APIs) go through the system `curl` binary if present; without curl you get a clear error. Local rigs need neither.
- Chat requests are non-streaming JSON (`stream: false`); the reply text is extracted from `message.content` (Ollama) or `choices[0].message.content` (OpenAI-compatible). One rig, many endpoint shapes.

## Security model

- `serve` binds **`127.0.0.1` by default**. A non-loopback bind without `ORCON_TOKEN` is **refused outright (fail-closed)**.
- With a token set, every route except `/healthz` requires the `x-orcon-token` header (the dashboard reads `?token=…`).
- API keys live only in environment variables named by the config (`api_key_env`) — never stored in the config file, never printed by any command.
- The server is single-threaded stdlib HTTP — demo-grade. Put it behind your own TLS/access control before exposing it anywhere.

## Environment variables

`OLLAMA_HOST`, `ORCON_CONFIG`, `ORCON_TOOLS_DIR` (doctor audit dir, default `~/tools`), `ORCON_HOST`, `ORCON_PORT`, `ORCON_TOKEN`.

## The legacy stack

`docs/AUDIT.md` in the repo dispositions every script in the old Python `~/tools` stack: folded into OrConX (doctor probing, constructor-style `init`, token discipline), retired in favour of the OpenCode Mac app (sessions, subagents, skills), or broken (`jobs.json` is empty, which crashes legacy `level.py` — OrConX's doctor reports it as FAIL instead of dying). The original scripts were not deleted; OrConX only reads their state files.

Back to [[Home]].

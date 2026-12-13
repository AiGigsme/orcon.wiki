# Getting started

## Quick start — Ollama + a small reliable model (a few terminal lines)

```sh
# 0) Ollama running? (missing? brew install ollama — or curl -fsSL https://ollama.com/install.sh | sh — then run: ollama serve)
ollama --version
# 1) Pull a small reliable model (~5GB, fits most rigs; Ollama auto-loads it on first chat)
ollama pull qwen3:8b
# 2) Build + point OrConX at your rig (detects endpoints, picks a default model that fits your RAM)
cargo build --release && ./target/release/orconx init --force
# 3) Verify the fit, then chat
./target/release/orconx doctor --fit 8
./target/release/orconx chat -m qwen3:8b "hello"
```

Or open the dashboard (`orconx serve`, http://127.0.0.1:8788): pick `qwen3:8b` in the model dropdown, hit **Load selected model** (green dot = connected), and chat — with a session name so it saves by default.

## Build and set up

```sh
cargo build --release
./target/release/orconx init     # probe endpoints, write ~/.orconx/config.json, pick a default model
./target/release/orconx doctor   # full rig + legacy-stack audit
./target/release/orconx models   # what can this rig run?
./target/release/orconx chat     # REPL (or: orconx chat -m qwen3:8b "hello")
./target/release/orconx serve    # dashboard + API on http://127.0.0.1:8788
```

`init` probes Ollama (`$OLLAMA_HOST`, default `http://127.0.0.1:11434`), LM Studio (`http://127.0.0.1:1234`) and llama.cpp (`http://127.0.0.1:8080`), keeps whichever answered (plus the Ollama entry always, so the rig works once Ollama starts), and picks a default model — embedding models excluded, coder/chat families preferred, then larger size. Re-run with `--force` to redo. If the config file already exists, plain `init` leaves it untouched and says so.

## Chat

- One-shot: `orconx chat "your prompt"` (optional `-m MODEL`, `--endpoint NAME`). With no prompt it starts a REPL over stdin — type lines to chat; history is kept in-session only.
- REPL commands: `/help`, `/models`, `/model [NAME]` (show/set the model used next), `/system [TEXT]` (set/clear a system prompt), `/clear` (forget history), `/exit`.
- No model named? OrConX resolves: explicit `-m` → config `default_model` → endpoint `default_model` → auto-picked from the endpoint's model list.

## Configuration

File: `$ORCON_CONFIG`, else `~/.orconx/config.json`, else `./orcon.json` if present. Hand-editable:

```json
{
  "endpoints": [
    { "name": "ollama", "kind": "ollama", "base_url": "http://127.0.0.1:11434" },
    { "name": "xai", "kind": "openai-compatible", "base_url": "https://api.x.ai/v1",
      "api_key_env": "XAI_API_KEY", "default_model": "grok-4" }
  ],
  "default_endpoint": "ollama",
  "default_model": "qwen3:8b"
}
```

**Secrets are never stored in the config and never printed.** An endpoint names an env var (`api_key_env`); the key is read at request time and sent only as a `Bearer` header.

Back to [[Home]].

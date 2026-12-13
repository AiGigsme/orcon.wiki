# Getting started

## Build and set up

```sh
cargo build --release
./target/release/orcon init     # probe endpoints, write ~/.orcon/config.json, pick a default model
./target/release/orcon doctor   # full rig + legacy-stack audit
./target/release/orcon models   # what can this rig run?
./target/release/orcon chat     # REPL (or: orcon chat -m qwen3:8b "hello")
./target/release/orcon serve    # dashboard + API on http://127.0.0.1:8788
```

`init` probes Ollama (`$OLLAMA_HOST`, default `http://127.0.0.1:11434`), LM Studio (`http://127.0.0.1:1234`) and llama.cpp (`http://127.0.0.1:8080`), keeps whichever answered (plus the Ollama entry always, so the rig works once Ollama starts), and picks a default model — embedding models excluded, coder/chat families preferred, then larger size. Re-run with `--force` to redo. If the config file already exists, plain `init` leaves it untouched and says so.

## Chat

- One-shot: `orcon chat "your prompt"` (optional `-m MODEL`, `--endpoint NAME`). With no prompt it starts a REPL over stdin — type lines to chat; history is kept in-session only.
- REPL commands: `/help`, `/models`, `/model [NAME]` (show/set the model used next), `/system [TEXT]` (set/clear a system prompt), `/clear` (forget history), `/exit`.
- No model named? OrCon resolves: explicit `-m` → config `default_model` → endpoint `default_model` → auto-picked from the endpoint's model list.

## Configuration

File: `$ORCON_CONFIG`, else `~/.orcon/config.json`, else `./orcon.json` if present. Hand-editable:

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

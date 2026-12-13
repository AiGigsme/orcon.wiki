# Troubleshooting

Start with `orconx doctor` — it prints PASS/WARN/FAIL per check and exits 1 if anything FAILs. Common items:

## "no endpoint answered" / endpoint DOWN

Start the service and re-probe: Ollama (`ollama serve` or the Ollama app, default `http://127.0.0.1:11434`), or set `OLLAMA_HOST` to wherever your Ollama actually listens. For LM Studio / llama.cpp endpoints, confirm the port (`1234` / `8080`) and that the base URL in your config has **no** `/v1` suffix — OrConX appends `/v1/...` itself for OpenAI-compatible endpoints.

## No models listed

The endpoint is up but empty: pull a model, e.g. `ollama pull qwen3:8b`, then `orconx models` again. (`init` picks a default only from models that exist at probe time — re-run `orconx init --force` after pulling, or set `default_model` in the config by hand.)

## `orconx serve` refuses to bind non-loopback

By design (fail-closed): binding beyond loopback requires a token. Either bind `127.0.0.1` (default), or set `ORCON_TOKEN` and pass it as the `x-orcon-token` header (`?token=…` for the dashboard).

## `401 token required` from the dashboard/API

With `ORCON_TOKEN` set, every route except `/healthz` needs the header. In the browser dashboard use `?token=<your-token>` once; it is then sent on API calls.

## Port already in use

Doctor's "serve port free" check tells you before you start. Something else owning the port is the usual cause (on the author's rig, ports 18789/18791 belong to another local gateway — always probe with doctor/`lsof -i :<port>` first). Pick another with `--port` or `ORCON_PORT`.

## HTTPS endpoint errors / "spawn curl" failures

Plain-http goes over std TCP; `https` endpoints need the system `curl` binary. If curl is missing you get a clear error saying so — install curl, or front the endpoint with a local http proxy. Local rigs (`http://127.0.0.1:…`) never hit this path.

## Doctor FAILs on the legacy `~/tools` checks

These are read-only audits of the old Python stack, not OrConX faults: a WARN on the level score means the last measurement is >2 days old, and a FAIL on `jobs.json` means that file is empty/invalid (which crashes legacy `level.py` — OrConX reports it and moves on). See `docs/AUDIT.md` in the repo for the full disposition. `orconx doctor --tools-dir <DIR>` points the audit elsewhere.

## "Will a 24GB model fit on my rig?" — RAM headroom and `--fit`

`orconx doctor` reports total/resident/free RAM, what's actually available for new models
(free + reclaimable pages), swap, loaded-model GB, and your top resident processes — so
"12GB allocated somewhere else" shows up by name. Then ask the exact question:

```sh
orconx doctor --fit 24    # PASS fits with margin / WARN fits only via reclaimable+swap / FAIL does not fit
```

The verdict keeps a 2GB safety margin for the system and your other apps. On the author's
36GB rig with ~21.6GB resident (incl. a loaded 8.8GB model), `--fit 24` correctly FAILs
(≈10.4GB available) while `--fit 8` PASSes. To make room: unload a model
(`ollama stop <model>`), close the top hogs doctor names, then re-run `--fit`.
Doctor is warn-only reporting — it never kills processes. (History: this reporting replaces
a retired auto-kill RAM guard that used to SIGTERM competing model servers to protect a
specific inference worker; that worker's stack is retired, and the guard's launch agent —
which never actually ran due to a plist argv bug — has been unloaded.)

## "No model loaded" / chat seems to do nothing

Normal Ollama behavior, not a broken rig: models load on first use (first chat, or the
dashboard's **Load selected model** button / `POST /api/load`) and unload after ~5 minutes
idle — so status often legitimately shows `loaded: none`. Pick a model in the dashboard
dropdown (blank = rig default from config), hit Load or just Send, and wait: a cold start
can take a minute. The dashboard is threaded, so status/X-Ray keep refreshing meanwhile;
Send disables during Load so the two don't race. A **green dot** next to the model selector
(and in Rig status) means that exact model is loaded and connected — grey means it isn't;
the dot refreshes every 5s, so it also clears itself when Ollama unloads the model after
idle keep-alive expires. To unload *now* instead of waiting: dashboard **Unload selected
model** button (or the per-model Unload in X-Ray's Loaded list), `orconx unload [-m MODEL]`,
or `POST /api/unload` — Ollama unloads immediately (`keep_alive: 0`) and the dots clear;
with no model named, every loaded model on the endpoint is unloaded. OpenAI-compatible
(server-managed) endpoints report unload as unsupported rather than pretending.

If chat fails or takes forever, suspect a default model that **doesn't fit your RAM**
(e.g. a 51GB model picked as default on a 36GB rig — this really happened). Check with
`orconx doctor --fit <size>` and the model sizes in `orconx models`, choose one that fits
(`init` now picks fitting defaults using currently-available RAM — re-run
`orconx init --force` to repick, or set `default_model` in `~/.orconx/config.json` by hand).

Back to [[Home]].

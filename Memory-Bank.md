# Memory bank — task-oriented persistence

OrConX's memory bank (`$ORCON_HOME/memory/`, default `~/.orconx/memory/`) is built for
**rebuilds**: a future session should reload *what was asked, what came back, what was
done, and how to redo/verify it* — in a few bullet lines, not a raw transcript dump.

## The three layers

- **`tasks.md` — task-oriented memory (the rebuild layer).** One small entry per task:
  the request, ≤5 bullet-point results, concrete actions, links, and build info,
  extracted deterministically from chat (no extra LLM call). Example:

  ```markdown
  ## #1 2026-12-13T15:58:16Z — how long to reach the sun current tech satelite
  - request: how long to reach the sun current tech satelite
  - result: Parker Solar Probe (2018): 7 years to first close approach (~38M miles) via Venus gravity assists
  - result: Realistic missions take 7-10 years to reach the Sun's vicinity
  - meta: model qwen3:8b · session dashboard (rescued from ephemeral tab) · source chat
  ```

- **`sessions/<name>.json`** — full raw chat transcripts (`{name, updated_unix, messages}`),
  resumed automatically when that session is next used.
- **`facts.md`** — quick one-line facts from `orconx remember` (keep them short).

## Persistence is on by default

CLI chat with no `--session` saves to `default`; dashboard/API chat with no `session`
saves to `dashboard` (the dashboard Session field comes prefilled). Every persisted
exchange also auto-creates a distilled task entry. Opt out explicitly when you mean it:
`--ephemeral` or `--session ""` (CLI), or clear the dashboard Session field /
send `"session": ""` (API). Ephemeral chats create neither a session nor a task entry.

## Logging build/session work by hand

```sh
orconx log-task "OrConX 0.5.1 green dot" \
  --request "show a green connected dot once a model is loaded" \
  --result "dot turns green exactly when selected/default model is in Ollama loaded set" \
  --build "cargo test 29/29, clippy/fmt clean" \
  --link https://github.com/AiGigsme/orconx/commit/39f70b2
orconx tasks sun                 # compact list, optional filter
orconx task 1                    # full entry
orconx recall cargo test         # searches tasks + facts + sessions, best hits first
```

Repeatable flags: `--result`, `--action`, `--link`, `--build`. Chat distillation extracts
the same fields automatically: result bullets prefer the model's own structured lines
(headings/bullets/numbering, capped at 5 × 160 chars), links from URLs (Markdown links
handled), actions/builds from command-looking lines and backtick spans — all capped and
de-duplicated, so entries stay rebuild-sized.

## Dashboard fields, demystified

The Memory bank panel has two separate, labeled actions (they used to share one
confusing button row):

- **Remember a fact** — type a short fact in the *big* box, then click **Remember fact**.
  Stored as one timestamped line in `facts.md`. (Persisted chats don't need this: they
  save automatically as sessions + task entries.)
- **Search memory** — type keywords in the *small* box, then click **Recall**. Searches
  task entries, facts, and saved sessions; hits show their source
  (`[task:#1 …]`, `[facts]`, `[session:…]`).

## Archive & restore

Snapshots of the whole bank live in `memory/archives/<id>/` (tasks/facts/sessions/reports
copies + `manifest.json` with counts — plain files, copy the folder anywhere):

```sh
orconx archive create --label pre-rig-move   # snapshot now
orconx archive list                           # id, created, file count
orconx archive restore <ID>                   # back into the bank (safety snapshot first!)
orconx archive restore <ID> --to DIR          # extract to a directory, bank untouched
```

Restoring into the live bank first takes a `pre-restore` safety archive, then replaces
tasks/facts/sessions/reports with the archived layers — so a restore is itself undoable
by restoring the safety archive. The dashboard Memory panel has Archive now + per-archive
Restore buttons, and `orconx doctor` counts archives in its memory-bank check.

## Portable by design

Point `ORCON_HOME` at any folder — a synced directory, an external drive — and the config
(`$ORCON_HOME/config.json`), tasks, sessions, and facts travel together between rigs:

```sh
ORCON_HOME=/Volumes/USB/orcon-home orconx chat --session rig-work
```

`orconx doctor` reports bank status (`memory bank … task(s), … fact(s), … session(s)`),
and warns only while the bank has never been written to. The dashboard's Memory bank
panel shows recent task entries, facts, and sessions with Remember/Recall controls.

This replaces the terminal-era continuity chain (session carry-over files + scheduler
jobs + heartbeat state) — whose state files could silently truncate and break every
consumer — with plain files the binary itself reads and writes. The old stack's health is
still audited by `orconx doctor` (read-only); see `docs/AUDIT.md` in the repo.

Back to [[Home]].

# Memory bank — persistence without restarting from scratch

OrCon chats persist across restarts in a plain-files memory bank under
`$ORCON_HOME/memory/` (default `~/.orcon/memory/`). No database, no server:

- `facts.md` — appended timestamped lines from `orcon remember`
- `sessions/<name>.json` — `{name, updated_unix, messages:[…]}` written by
  `orcon chat --session NAME` after every exchange

## Use it

```sh
orcon remember "The rig's Ollama allows browser origins: OLLAMA_ORIGINS=*"
orcon recall ollama origins          # search facts + saved sessions, best hits first
orcon recall                         # no query: most recent facts

orcon chat --session rig-work        # history saved after every exchange…
orcon chat --session rig-work "…continuing tomorrow: resumes with full history"
orcon sessions                       # name, message count, last updated
```

Without `--session`, chat history is in-session only and is gone when the process exits.
`/clear` in the REPL also persists the wipe, so a cleared session stays cleared after restart.

## Portable by design

Point `ORCON_HOME` at any folder — a synced directory, an external drive — and the config
(`$ORCON_HOME/config.json`), sessions, and facts travel together between rigs:

```sh
ORCON_HOME=/Volumes/USB/orcon-home orcon chat --session rig-work
```

`orcon doctor` reports bank status (`memory bank … fact(s), … session(s)`), and warns while
the bank is still empty so ephemeral chat is never a silent surprise.

This replaces the terminal-era continuity chain (session carry-over files + scheduler jobs +
heartbeat state) — whose state files could silently truncate and break every consumer — with
files the binary itself reads and writes. The old stack's health is still audited by
`orcon doctor` (read-only); see `docs/AUDIT.md` in the repo for the full disposition.

Back to [[Home]].

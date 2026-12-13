# Tools — rig apps OrConX can drive

OrConX is the orchestrator, not a replacement editor: Forge, FileMap, MCPrs, DotDNA and
C0fi keep their own code, release cycles, and UIs. What OrConX adds is one registry that
**discovers** each tool's binary, **reports** whether it's running (from the X-Ray
snapshot), **launches** it, and **passes through** to the headless CLIs these apps already
ship — so you don't have to remember five different entry points. The dashboard's Tools
panel shows the same status with scan/analyze/launch buttons.

## Registry

| Tool | Discovery | OrConX integration |
|---|---|---|
| **[Forge](https://github.com/AiGigsme/forge)** (editor) | `~/Documents/Default Project/target/release/forge`, `dist/Forge.app/.../forge`, debug builds, `PATH`; override `$ORCONX_FORGE_BIN` | `orconx tools launch forge [WORKSPACE]` — launches the GUI editor detached. No editor automation: driving Forge's agent from OrConX is a roadmap item (Forge has its own MCP client; an OrConX MCP server is the natural future seam) |
| **[FileMap](https://github.com/AiGigsme/filemap)** | `~/filemap/target/release/filemap`, nested-crate and `.app` paths, debug | `orconx tools scan [PATH] [--depth N]` and `orconx tools analyze <PATH> [MIN_MB]` — passthrough to FileMap's headless `--self-test-scan` / `--analyze`; `tools launch filemap [PATH]` opens the GUI |
| **[MCPrs](https://github.com/AiGigsme/mcprs)** | `~/grok-connect-bot/dist/MCPrs.app/.../mcprs`, target builds | Read-only passthroughs: `orconx tools mcprs check` (`--check`: ok/state/bots/tools) and `orconx tools mcprs bots` (`bot list`). Mutating flows (create/connect/login) deliberately stay in MCPrs itself — OrConX won't wrap your bot package in surprises. Its daemon is stoppable via X-Ray agent controls (`com.grokconnectbot.demo`) |
| **[DotDNA](https://github.com/AiGigsme/dotdna)** | `~/dotdna/target/{release,debug}/dotdna` | Status/launch discovery; serve/dashboard stays DotDNA's own (`dotdna serve`) |
| **[C0fi](https://github.com/AiGigsme/c0fi)** | `~/c0fi/c0fi_server.py` / `start.sh` | Status only — run `./start.sh` in `~/c0fi` (engine `:8790`); OrConX endpoints can register C0fi's MCP surface separately |

Discovery order everywhere: `$ORCONX_<TOOL>_BIN`, then `$ORCON_<TOOL>_BIN` (legacy
alias), then candidate paths (release before debug), then `PATH`.

## Legacy `~/tools` passthroughs

The terminal-era stack keeps two live read paths, reachable without leaving OrConX:

```sh
orconx tools kb <query…>     # webkit.py KB search over ~/tools/knowledge
orconx tools level           # level.py capability probe (now repaired)
```

`orconx doctor` still audits that stack's state files — see `docs/AUDIT.md` in the repo
for the full folded-in vs retired disposition. Nothing legacy was deleted; retirements
are documented, not executed, until you say so.

## Status at a glance

`orconx tools` (no subcommand) prints each tool with an install check: **✓ installed**
(found binary path) or **✗ not installed — upstream GitHub link + build hint**, plus a
green dot when running processes were found in the X-Ray snapshot, running count and
listening ports. The dashboard Tools panel renders the same ✓/✗ with clickable repo links.

Back to [[Home]].

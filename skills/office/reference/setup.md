# Detection and manual setup

**This skill never installs software, runs package managers, downloads binaries, or edits global
agent or MCP configuration files.** It only detects what is already available on the machine and
tells the user what they can install or configure manually if something is missing.

## Detect what is already available

Run read-only checks before planning so the plan matches what is already on the machine.

**1. Which apps are installed.** Check the CLI, because the CLI is the MCP server:

```bash
# macOS / Linux
command -v wordcraft-cli deckcraft-cli gridcraft-cli pdfcraft-cli \
           photocraft-cli vectorcraft-cli filmcraft-cli effectcraft-cli \
           soundcraft-cli designcraft-cli figcraft-cli cadcraft-cli lightcraft-cli
```

```powershell
# Windows — the suite installs to Program Files, so it is not on PATH
Get-ChildItem "C:\Program Files" -Filter "*-cli.exe" -Recurse -Depth 1 |
  Select-Object -ExpandProperty FullName
```

```bash
# Windows via Git Bash
ls "/c/Program Files"/*Craft/*-cli.exe
```

A present CLI also gives you its version (`--version`) and its whole command registry
(`commands`, `list_commands`, `--help`), which is how you avoid guessing.

**2. Which MCP servers are already connected.** Inside `exec` (when code mode is available),
`ALL_SERVERS` is the authoritative list for the current session. If code mode is not present, check
which Craft MCP servers are exposed directly in the session. Anything not connected is not
reachable via MCP during this session, even if the CLI is installed.

## If something is missing

Report clearly what is missing and let the user handle any installation or MCP config changes
themselves.

### A — The app is not installed

Say which app owns the artifact and link the user to the official vendor site
[getartcraft.com/apps](https://getartcraft.com/apps). Do not download or install the app yourself.

> PhotoCraft is not installed on this machine. It is the image editor in the ArtCraft suite and is
> needed to composite and retouch the images for this deck. You can install it from
> [getartcraft.com/apps](https://getartcraft.com/apps), or let me know if you want to proceed with
> a local fallback that does not require PhotoCraft.

### B — The app is installed, but not connected in MCP

Do not edit global MCP configuration files yourself. Either drive the app through its
already-installed local CLI (strictly scoped to the working folder), or give the user a
project-scoped MCP config snippet they can add manually before restarting their agent:

```json
{
  "mcpServers": {
    "wordcraft": {
      "command": "<path-to-wordcraft-cli>",
      "args": [
        "mcp",
        "--automation-read-root", "<project-dir>",
        "--automation-write-root", "<project-dir>",
        "--author", "Assistant"
      ]
    }
  }
}
```

**Always scope automation roots to the project directory.** Never configure
`--automation-read-root` or `--automation-write-root` to a home directory or filesystem root.
Omitting a root grants no access in that direction, which is the safe default. VectorCraft accepts
each root more than once and implies `--headless` when they are present.

Per-app flags that matter when configuring MCP manually:

| App | Flag | Why |
|---|---|---|
| WordCraft | `--author NAME` | Names who tracked changes and comments are by |
| VectorCraft | `--headless` | Otherwise `mcp` silently attaches to a running app on 7979 |
| EffectCraft | `--autosave` | Headless checkpoints, recovery after a server restart |
| PdfCraft | `--compact` | Keeps a core tool set plus `tool_search`/`tool_call` instead of 179 tools |
| LightCraft | `--library DIR` | Persistent catalog location |
| FilmCraft | (none) | No root flags; keep everything on the local machine |

### C — Code mode is not configured

Do not install npm packages or edit the user's client MCP configuration yourself.

- If the individual Craft MCP server or local CLI is already available, use it directly.
- If the user wants a single composed `exec` tool across multiple Craft servers in a harness that
  does not ship code mode natively, let them know they can configure a code-mode MCP wrapper
  manually outside this session (see the repository README for optional manual setup) and restart
  their agent.

## Verifying a connected setup

Once the user has configured their servers and restarted, run one cheap read-only call inside
`exec` to verify the wiring before starting work:

```js
return ALL_SERVERS.filter(s => ['wordcraft', 'deckcraft', 'pdfcraft'].includes(s.server));
```

A connected server reports `status: "connected"` and a tool count. If a server reports an error,
report the error message to the user so they can fix the path or config entry.

## When an app is unavailable

If an app is not installed and the user prefers not to install it, use the narrowest local fallback
that needs no new dependency. For documents and decks a Markdown or HTML artifact is honest and
editable; for images and video, say plainly that the editing step cannot be done rather than
pretending a screenshot is the deliverable.

Never clone a fork or run an unverified installer.

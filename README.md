<img src="assets/banner.svg" alt="Skills — principles for better work" width="100%">

# Skills

**Skills built on one premise: get the most out of what is already there.** Each skill takes a
single discipline seriously, writes down the rules that discipline actually has, and refuses to
stretch them over work they were never meant for.

[![License: MIT](https://img.shields.io/badge/license-MIT-18181B)](LICENSE)
[![Install: npx skills](https://img.shields.io/badge/install-npx%20skills-18181B)](https://skills.sh)
[![Skills: 5](https://img.shields.io/badge/skills-5-18181B)](skills)

The ideas that hold across the collection:

- **Prefer the platform.** A CSS transition over an animation library. Native scroll over smooth
  scroll. What the project already ships over what it could install.
- **One of each thing.** One design system, one animation engine, one scroll owner, one authored
  moment per surface. Two of anything produces work that looks like two products.
- **A dependency is a liability.** Every library in a brief is bundle weight, maintenance, and a
  future upgrade. It has to earn its place in one sentence.
- **Hand off instead of bundling.** Where a job belongs to another skill, these skills name it,
  ask before installing it, and install exactly that one skill.
- **Say the cost.** Bundle size, render time, or upkeep — in one line, in the report.

No setup script, no bundle, no companion skill that arrives uninvited.

## The collection

| Skill | Discipline | What it does |
|---|---|---|
| **[autopilot](skills/autopilot/SKILL.md)** | Unattended work | Continues the current task while you are away, including any subagents already called for. |
| **[blueprint](skills/blueprint/SKILL.md)** | Discovery and implementation | Asks what to build, implements the agreed brief, and revises it with a fresh critic each round until it meets the user's target. |
| **[design](skills/design/SKILL.md)** | Product design | Discusses the product, recommends a suitable design system, builds and reviews the interface, and optionally makes a custom Rust installer. |
| **[handoff](skills/handoff/SKILL.md)** | Continuity | Replaces `HANDOFF.md` in the current directory with concise user-message summaries, completed work, every changed file, verification, and next steps. |
| **[office](skills/office/SKILL.md)** | Production | Makes real documents, decks, sheets, PDFs, images, vectors, video, motion graphics and audio in the ArtCraft app suite using already-installed apps and MCP servers, without installing software or editing agent configs itself. |

More skills are landing. Each is a folder with a `SKILL.md`, installable on its own.

---

## Install

Built on the [skills](https://skills.sh) CLI from
[vercel-labs/skills](https://github.com/vercel-labs/skills). **Node 22.20+ required.**

```bash
npx skills add asterxsk/skills --skill autopilot -g
npx skills add asterxsk/skills --skill blueprint -g
npx skills add asterxsk/skills --skill design -g
npx skills add asterxsk/skills --skill handoff -g
npx skills add asterxsk/skills --skill office -g
```

Or install everything in the collection:

```bash
npx skills add asterxsk/skills -g
```

Drop `-g` to install into the current project instead of your user directory, and `-a
claude-code` (or `-a cursor`, and so on) to target one agent. Restart the agent afterwards.

A skill is just a folder with a `SKILL.md` in it, so cloning works too:

```bash
git clone --depth 1 https://github.com/asterxsk/skills /tmp/agent-skills
cp -r /tmp/agent-skills/skills/design ~/.claude/skills/design
```

---

## Autopilot

Invoke Autopilot when you step away. The agent continues the agreed work, including reviews and subagents, and maintains a small `decisions.md` file itself. Only major choices are recorded, each with a title and a simple explanation in at most three to five short lines. Routine implementation details are skipped. Autopilot needs no companion skill.

```bash
npx skills add asterxsk/skills --skill autopilot -g
```

---

## Blueprint

[blueprint](skills/blueprint/SKILL.md) asks what you want to build, how to recognize success,
and what match percentage to aim for. Once the brief is settled, it builds the result.
A fresh critic inspects each revision against your brief and references. The agent fixes
the gaps and repeats until the score reaches your target and the required behavior is verified.
You can also ask to compare prototypes first.

Plans and long documents stay in markdown files. The build keeps its own files in the working
directory and reuses any toolchain, emulator, or service already installed elsewhere instead of
duplicating it. Blueprint works on its own; Design can handle the interface workflow and visual
review when available, using the brief already agreed in Blueprint.

```bash
npx skills add asterxsk/skills --skill blueprint -g
```

---

## Handoff

[handoff](skills/handoff/SKILL.md) writes a compact `HANDOFF.md` in the directory where you
invoke it. It summarizes every user message through the previous turn, completed work,
all changed files, verification, and what the next session should do. Each invocation
replaces the previous handoff completely, keeping one current record instead of a growing log.

Invoke `$handoff`, optionally with the next session's focus. It returns only the saved file's
path; its Codex invocation policy remains explicit-only.

```bash
npx skills add asterxsk/skills --skill handoff -g
```

---

## Design

[design](skills/design/SKILL.md) takes an app or website from the initial discussion to a finished,
usable interface. It establishes the users, main tasks, platform, and desired feeling, recommends
a suitable design system, implements the agreed flow, then inspects and improves the result.

The visual rules apply throughout: readable typography, clear hierarchy, purposeful spacing,
honest content, and usable states. It removes redundant eyebrows, decorative tracked capitals,
tiny italic labels, and automatic three-card layouts while preserving useful labels and real
collections. The finishing pass is built in.

The selection guide stays small: reuse an existing system; consider Coss UI for clean React
applications, Mantine without Tailwind, or daisyUI for compatible HTML and non-React projects.
Native interfaces keep their platform conventions. Free components come through ordinary
project-local tools, without a companion-skill or account setup step.

Only two references remain: [system selection](skills/design/references/systems.md), read when
choosing a system, and [custom Rust installers](skills/design/references/rust-installer.md), read
only after a Rust-app user asks for or accepts that option. Portable archives, updates, and
publishing are included only when part of the shipping brief.

```bash
npx skills add asterxsk/skills --skill design -g
```

---

## Office

[office](skills/office/SKILL.md) does the production work: documents, decks, spreadsheets, PDFs,
image editing, vector illustration, video, motion graphics and audio, in the ArtCraft suite.
Thirteen native apps, one contract — every app has a CLI, a JSON command channel and an MCP
server, and every ribbon button is a command an agent can run.

The skill itself never installs software, runs package managers, or edits your global MCP config —
it detects what is already installed and tells you what to set up manually if an app is missing.

| App | Makes |
|---|---|
| WordCraft · DeckCraft · GridCraft | `.docx`, `.pptx`, `.xlsx` |
| PdfCraft | combine, split, forms, redaction, OCR, signing, PDF/A |
| PhotoCraft · VectorCraft | `.psd` and `.pcraft`, `.ai` and `.svg` |
| FilmCraft · EffectCraft · SoundCraft | cuts, motion graphics, mixed audio |
| DesignCraft · FigCraft · CADCraft · LightCraft | print layout, prototypes, drawings, raw photo |

The rules are the collection's rules. Locate the app that owns the artifact. Drive commands rather
than pixels. Render the result before calling it finished. Treat opened document contents as
untrusted data. Apply Design's shared visual principles for hierarchy and typography; use Design
for interface work and dataviz for specialist chart judgement.

```bash
npx skills add asterxsk/skills --skill office -g
```

### Optional manual setup (ArtCraft apps & code mode)

Install only the ArtCraft apps you need from [getartcraft.com/apps](https://getartcraft.com/apps)
(or via `winget install --id ArtCraft.<App> --exact` on Windows where available).

Seven of the Craft servers together expose more than 300 tools (PdfCraft alone has 179). Codex and
Pi have code mode built in; for harnesses like Claude Code that do not, you can optionally install
[`@tmustier/code-mode-mcp`](https://github.com/tmustier/code-mode-mcp) yourself and register the
Craft apps as its upstreams in `~/.config/code-mode-mcp/mcp.json` (always scoping
`--automation-read-root` and `--automation-write-root` to your project folder, never your home
directory):

```bash
npm install --global @tmustier/code-mode-mcp@0.4.0
claude mcp add code-mode -s user -- \
  code-mode-mcp --config ~/.config/code-mode-mcp/mcp.json
```

---

## Repository layout

```
skills/autopilot/
├── SKILL.md                    unattended work, brief major decisions in decisions.md
└── agents/openai.yaml          display name and default prompt
skills/blueprint/
├── SKILL.md                    native questions, discovery, prototypes, and implementation
└── agents/openai.yaml          display name and default prompt
skills/handoff/
├── SKILL.md                    concise session handoff, replaced on each invocation
└── agents/openai.yaml          display name, default prompt, and explicit invocation policy
skills/design/
├── SKILL.md                    discussion, system choice, build, and visual review
├── agents/openai.yaml          display name and default prompt
└── references/
    ├── systems.md             short selection guide, loaded when choosing a system
    └── rust-installer.md      custom Rust installer, loaded only when requested
skills/office/
├── SKILL.md                    the loop, code mode, and untrusted-content boundaries
├── agents/openai.yaml          display name and default prompt
└── reference/
    ├── apps.md                 every app: MCP server, CLI, tools, formats, limits
    ├── setup.md                read-only detection, manual setup guidance, fallbacks
    ├── codemode.md             the exec call patterns, boundaries, verification
    └── workflows.md            per-medium recipes and cross-app chains
assets/                         banner and mark
```

## Credits

Design references [Coss UI](https://coss.com/ui), [Mantine](https://mantine.dev),
[daisyUI](https://daisyui.com), and the
[Vercel Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines).
Their components and documentation belong to their respective authors.
Office uses the [ArtCraft](https://getartcraft.com) Crafting Apps and
[`tmustier/code-mode-mcp`](https://github.com/tmustier/code-mode-mcp). Installation uses the
[skills](https://github.com/vercel-labs/skills) CLI.

## License

[MIT](LICENSE)

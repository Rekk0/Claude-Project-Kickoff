# project-kickoff

A Claude Code skill that guides you through a structured project kickoff: from raw idea to a confirmed, fully automated development plan.

## Install

Using the [`skills`](https://github.com/vercel-labs/skills) CLI (recommended — cross-platform, works with Claude Code, Codex, Cursor, OpenCode, and more):

```bash
npx skills add Rekk0/Claude-Project-Kickoff
```

The CLI auto-detects `SKILL.md` at the repo root and installs into the right location for your agent. After install, restart Claude Code (or start a new session) and invoke with `/project-kickoff`, or just describe your idea.

**Manual install** (if you'd rather skip the CLI):

```bash
# macOS / Linux
git clone https://github.com/Rekk0/Claude-Project-Kickoff ~/.claude/skills/project-kickoff
```

```powershell
# Windows (PowerShell)
git clone https://github.com/Rekk0/Claude-Project-Kickoff "$env:USERPROFILE\.claude\skills\project-kickoff"
```

To uninstall, remove the `project-kickoff` directory under `~/.claude/skills/` (or use `npx skills remove project-kickoff`).

## File layout

```
project-kickoff/
├── SKILL.md    ← skill instructions (loaded automatically by Claude Code)
└── README.md   ← this file
```

## What it does

Runs a 7-stage interactive workflow, producing three documents and initializing the autonomous coding agent:

| Stage | What happens |
|-------|-------------|
| 1 · Idea Intake | Claude asks about your idea, goals, users, features, and constraints |
| 2 · Draft design | Writes `project-design.md` to your project directory |
| 3 · Design review | You review and confirm (or request changes) — iterates until confirmed |
| 4 · Draft plan | Writes `implement-plan.md` with phases, steps, token budgets, and quota protocol |
| 5 · Plan review | You review and confirm — iterates until confirmed |
| 6 · Draft & confirm architecture | Writes `architecture.md`: file/function responsibility map for the coding agent — iterates until confirmed |
| 7 · Kickoff | Writes `PROGRESS.md`, prints a summary with start instructions |

Claude will not move to the next stage without your explicit confirmation.

## Usage

Navigate to your project directory, then:

```
/project-kickoff
```

Or describe your idea and Claude will recognize it:

> "I want to build a desktop app that does X, run the project kickoff"

## Output files

After the skill completes, your project directory will contain:

| File | Purpose |
|------|---------|
| `project-design.md` | Product design: vision, features, architecture, UX, risks |
| `implement-plan.md` | Phased implementation plan with token budgets and quota management |
| `architecture.md` | File and function responsibility map; the coding agent reads and updates this as it works |
| `PROGRESS.md` | Initialized progress tracker for the autonomous coding agent |

## Starting the coding agent

After kickoff, open a **new** Claude Code session in your project directory and say:

> "Start the project, follow implement-plan"

The agent will read `PROGRESS.md` → find the first step → consult `architecture.md` for file/function responsibilities → begin executing.

## How the coding agent runs autonomously

The generated `implement-plan.md` includes a built-in protocol:

- **Token quota guard**: tracks tokens spent per 5-hour window; pauses automatically if the next step would exceed the limit
- **Phase cleanup**: after each phase checkpoint, the agent writes a phase summary to `PROGRESS.md`, syncs decisions to memory files, runs `/clear`, and resumes in a fresh context window
- **Architecture sync**: any new file, renamed file, or changed function signature must be reflected in `architecture.md` in the same step
- **Resume on restart**: any new session reads `PROGRESS.md` first and continues from `next_step`

## Requirements

- Claude Code CLI
- Git (for install)
- A project directory to work in (can be empty)

## License

MIT

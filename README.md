# project-kickoff

A Claude Code skill that guides you through a structured project kickoff: from raw idea to a confirmed, fully automated development plan.

## Location

```
C:\Users\lsy10\.claude\skills\project-kickoff\
├── SKILL.md    ← skill instructions (loaded automatically by Claude Code)
└── README.md   ← this file
```

## What it does

Runs a 6-stage interactive workflow, producing two documents and initializing the autonomous coding agent:

| Stage | What happens |
|-------|-------------|
| 1 · Idea Intake | Claude asks about your idea, goals, users, features, and constraints |
| 2 · Draft design | Writes `project-design.md` to your project directory |
| 3 · Design review | You review and confirm (or request changes) — iterates until confirmed |
| 4 · Draft plan | Writes `implement-plan.md` with phases, steps, token budgets, and quota protocol |
| 5 · Plan review | You review and confirm — iterates until confirmed |
| 6 · Kickoff | Writes `PROGRESS.md`, prints a summary with start instructions |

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
| `PROGRESS.md` | Initialized progress tracker for the autonomous coding agent |

## Starting the coding agent

After kickoff, open a **new** Claude Code session in your project directory and say:

> "Start the project, follow implement-plan"

The agent will read `PROGRESS.md` → find the first step → begin executing.

## How the coding agent runs autonomously

The generated `implement-plan.md` includes a built-in protocol:

- **Token quota guard**: tracks tokens spent per 5-hour window; pauses automatically if the next step would exceed the limit
- **Phase cleanup**: after each phase checkpoint, the agent writes a phase summary to `PROGRESS.md`, syncs decisions to memory files, runs `/clear`, and resumes in a fresh context window
- **Resume on restart**: any new session reads `PROGRESS.md` first and continues from `next_step`

## Requirements

- Claude Code CLI
- A project directory to work in (can be empty)

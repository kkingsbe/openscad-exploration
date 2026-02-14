# OpenSCAD in Docker — Agent Exploration Project

An automated multi-agent system that explores, documents, and demonstrates how to use
[OpenSCAD](https://openscad.org/) for parametric CAD modeling inside Docker containers.

## What This Is

Four scheduled AI agents collaborate to:

1. **Explore** how OpenSCAD works headless in Docker
2. **Build** a sample composable CAD project
3. **Render** comprehensive visual outputs
4. **Review** and refine the workflow documentation

The primary output is `WORKFLOW.md` — a complete, verified guide for using OpenSCAD
in Docker with composable project patterns.

## Agent Architecture

```
WORKFLOW.md ◄──────── living document, refined each cycle
    │
    ├── Explorer    writes findings ──────►│
    ├── Builder     reads & follows ◄──────┤
    ├── Renderer    reads & follows ◄──────┤
    └── Reviewer    verifies & rewrites ──►│
```

| Agent | Schedule | Role | Reads | Writes |
|-------|----------|------|-------|--------|
| Explorer | :00 | Research OpenSCAD capabilities | — | WORKFLOW.md, experiments/ |
| Builder | :15 | Build sample project | WORKFLOW.md | sample-project/ |
| Renderer | :30 | Render all outputs | WORKFLOW.md, sample-project/ | renders/ |
| Reviewer | :45 | Verify & refine | Everything | WORKFLOW.md, fixes |

Agents run every 2 hours, staggered by 15 minutes. Each has session continuity —
they can be interrupted and will resume where they left off.

## Key Files

| File | Purpose |
|------|---------|
| `WORKFLOW.md` | Living workflow guide (the main deliverable) |
| `BLOCKERS.md` | Issues blocking agent progress |
| `STATUS.md` | Cross-agent status report (written by Reviewer) |
| `gastown.toml` | Agent scheduling configuration |
| `prompts/` | Agent prompt files |
| `experiments/` | Explorer's test files |
| `sample-project/` | Builder's composable CAD project |

## Session Continuity

Each agent uses marker files and state files to track progress:

| Agent | Marker | State File | Done Signal |
|-------|--------|-----------|-------------|
| Explorer | `.explorer_in_progress` | `EXPLORER_STATE.md` | `.explorer_done` |
| Builder | `.builder_in_progress` | `BUILDER_STATE.md` | `.builder_done` |
| Renderer | `.renderer_in_progress` | `RENDERER_STATE.md` | `.renderer_done` |
| Reviewer | `.reviewer_in_progress` | `REVIEWER_STATE.md` | `.reviewer_done` |

## Running

```bash
# Validate configuration
gastown validate

# Run a specific agent manually
gastown run explorer
gastown run builder
gastown run renderer
gastown run reviewer

# Start the scheduler (runs all agents on their cron schedules)
gastown up

# View logs
gastown logs explorer
gastown logs --follow
```

## Dependencies

The agents expect a Docker environment with:
- Ubuntu base image
- `apt-get` package manager
- `git` for commits
- Internet access to install `openscad` and `xvfb`
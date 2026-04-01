# Claude Agent System

This project uses a structured multi-agent system for Python development.
Agents collaborate via Markdown files in `agent/` and share project state via
`decisions.md` and `codebase_map.md` at the project root.

## How to Start

When given a task, read these two files first — in this order:
1. `agent/orchestrator.md` — your role as the entry point and how to route the task
2. `agent/flow.md` — the full agent call sequence, decision rules, and all YAML schemas

For project history and context:
- `decisions.md` — architecture decisions and rationale (read at every session start)
- `codebase_map.md` — current module index

## File Index

### System Files (`agent/` — stable, rarely change)
| File | Purpose |
|---|---|
| `agent/orchestrator.md` | Entry point: routing, dispatch, iteration, pre/post-flight |
| `agent/planner.md` | Decomposes large tasks into approved sub-task plans |
| `agent/developer.md` | Implements code, tests, and documentation |
| `agent/reviewer.md` | Reviews code quality, approves or requests changes |
| `agent/flow.md` | Full sequence diagrams, decision trees, and all YAML schemas |
| `agent/conventions.md` | Python coding standards (PEP 8, type hints, modularity) |
| `agent/documentation_rules.md` | Docstring format and README rules |
| `agent/architecture.md` | Project folder layout and module placement rules |

### Project Artifact Files (project root — change per task)
| File | Purpose |
|---|---|
| `decisions.md` | Architecture Decision Records — read at every session start |
| `codebase_map.md` | Live module index — updated by Orchestrator after each completed plan |

### Runtime Files (`.agent/` — created during execution, gitignored)
| File | Purpose |
|---|---|
| `.agent/status.md` | Task status table (updated each dispatch cycle) |
| `.agent/session.md` | Current session notes |
| `.agent/plans/plan_<id>.md` | Plans awaiting user approval |
| `.agent/reviews/review_<task_id>.md` | Reviewer output per task |

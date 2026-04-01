# Agent Flow

This file is the canonical reference for how agents interact. All YAML schemas are
defined here. Role files reference this file; do not duplicate schemas elsewhere.

---

## Sequence Diagrams

### Path A: Small Task

```
User
 │
 ▼
Orchestrator
 │  reads: agent/flow.md, agent/architecture.md,
 │         decisions.md, codebase_map.md, .agent/status.md
 │
 │  pre-flight checks
 │
 ▼
Developer (type: small)
 │  reads: agent/conventions.md, agent/documentation_rules.md,
 │         agent/architecture.md, input_artifacts
 │         + previous_review (if iteration)
 │
 │  produces: code + docstrings + type hints + unit tests
 │
 ▼
Reviewer
 │  reads: agent/conventions.md, agent/documentation_rules.md,
 │         output_artifacts, developer output block
 │
 │  writes: .agent/reviews/review_<task_id>.md
 │
 ├─ verdict: approved ──────────────────────────────────────────► post-flight
 │
 └─ verdict: needs_changes
     │  iteration += 1
     ├─ iteration < 3 ──► Developer (re-dispatch with previous_review set)
     └─ iteration == 3 ──► ESCALATE TO USER
```

### Path B: Large Task

```
User
 │
 ▼
Orchestrator
 │  (same reads as Path A)
 │
 ▼
Planner
 │  reads: agent/flow.md, agent/architecture.md, agent/conventions.md
 │         + decisions.md, codebase_map.md (if cross-module)
 │
 │  writes: .agent/plans/plan_<id>.md
 │
 ▼
USER APPROVAL (plan must be explicitly approved before continuing)
 │
 ▼
Orchestrator dispatches sub-tasks by parallel group:
 │
 ├─ Group N (parallel): spawn independent Developer subagents simultaneously
 │   └─ Each: Developer → Reviewer → [iterate] → done
 │
 ├─ Group N+1 (sequential after Group N): dispatch after all Group N tasks pass
 │   └─ Each: Developer → Reviewer → [iterate] → done
 │
 └─ Final group: documentation task
     └─ Developer (type: docs) → Reviewer → [iterate] → done
 │
 ▼
post-flight
```

### Path C: Refactor Task

```
Trigger:
  - User explicit request, OR
  - Reviewer output contains refactor_needed: true (queued after current task completes)
  - Orchestrator detects module exceeds size/complexity guidelines

Orchestrator
 │
 ▼
Developer (type: refactor)
 │  reads: same as small task, plus existing source files
 │  constraint: preserve public API, all existing tests must pass
 │
 ▼
Reviewer
 │  checks: same checklist + verifies public API unchanged + tests pass
 │
 ├─ approved ──► post-flight (update codebase_map.md, decisions.md)
 └─ needs_changes ──► same iteration loop as Path A (max 3 cycles)
```

---

## Decision Points

### Small vs. Large Task

| Condition | Route |
|---|---|
| Single function or module, clear scope | Small (Path A) |
| Touches > 1 module | Large (Path B) |
| Requires new architecture decisions | Large (Path B) |
| Requirements are ambiguous | Large (Path B) — Planner surfaces ambiguities |
| Estimated > ~50 lines of net new logic | Large (Path B) |

### Iteration Limit

```
iteration 1: Developer dispatched → Reviewer → needs_changes
iteration 2: Developer re-dispatched (reads review file) → Reviewer → needs_changes
iteration 3: Developer re-dispatched → Reviewer → needs_changes → ESCALATE TO USER
```

After 3 failed cycles, Orchestrator stops and presents the outstanding issues to the
user for guidance. Do not continue iterating.

---

## Pre-flight Checklist (Orchestrator)

Before dispatching any Developer task:
1. Verify target directories exist (or note in task that Developer must create them)
2. Check `.agent/status.md` — flag conflicts if another task is in-progress on the same files
3. If tests exist, run them to establish a baseline (note failures before work begins)

## Post-flight Checklist (Orchestrator)

After all tasks in a session complete:
1. Run full test suite — verify no regressions introduced
2. Update `codebase_map.md` with new/modified modules
3. Append to `decisions.md` if significant choices were made during the session
4. Update `.agent/status.md` — mark all completed tasks as `done`
5. Present summary to user: what was built, what decisions were recorded, any open items

---

## File Dependency Graph

```
CLAUDE.md
 └── reads → agent/orchestrator.md, agent/flow.md (session start)
              decisions.md, codebase_map.md (project context)

agent/orchestrator.md
 ├── reads → agent/flow.md (this file — for routing rules)
 ├── reads → agent/architecture.md (for structural decisions)
 ├── reads → decisions.md, codebase_map.md (project state)
 ├── reads → .agent/status.md (task state)
 ├── writes → .agent/status.md (after each dispatch)
 ├── writes → .agent/session.md (session log)
 └── dispatches → Planner, Developer, Reviewer

agent/planner.md
 ├── reads → agent/flow.md, agent/architecture.md, agent/conventions.md
 ├── reads → decisions.md, codebase_map.md (when cross-module)
 └── writes → .agent/plans/plan_<id>.md

agent/developer.md
 ├── reads → agent/conventions.md, agent/documentation_rules.md, agent/architecture.md
 ├── reads → input_artifacts (source files specified in dispatch)
 ├── reads → .agent/reviews/review_<task_id>.md (if previous_review is set)
 ├── writes → src/**, tests/unit/**, README.md, docs/** (per task type)
 └── writes → decisions.md (appends ADR entries when applicable)

agent/reviewer.md
 ├── reads → agent/conventions.md, agent/documentation_rules.md
 ├── reads → output_artifacts (files Developer produced)
 └── writes → .agent/reviews/review_<task_id>.md

decisions.md       ← read by: Orchestrator, Planner (when cross-module), Developer
                   ← written by: Developer (appends), Orchestrator (post-flight)

codebase_map.md    ← read by: Orchestrator, Planner
                   ← written by: Orchestrator (post-flight)

.agent/status.md   ← read by: Orchestrator (pre-flight)
                   ← written by: Orchestrator (after each dispatch)
```

---

## YAML Schemas (Canonical Definitions)

### Task Dispatch (Orchestrator → any agent)

```yaml
task_id: string          # e.g. "T001", "T_docs"
type: small | large | docs | refactor
title: string
description: string      # precise: what, where, what to test
context_files:           # agent/ .md files the agent MUST read
  - agent/conventions.md
  - agent/architecture.md
input_artifacts:         # existing source files to read
  - src/existing_module.py
output_artifacts:        # files the agent must produce or modify
  - src/new_module.py
  - tests/unit/test_new_module.py
dependencies: []         # task_ids from prior groups that must be complete
previous_review: null    # path to .agent/reviews/review_<id>.md if re-dispatch
```

### Developer Output

```yaml
task_id: string
status: complete | partial | blocked
files_modified:
  - src/module.py
files_created:
  - src/new_module.py
  - tests/unit/test_new_module.py
test_status: passed | failed | not_run
decisions:
  - D001   # IDs of entries appended to decisions.md; empty list if none
blocker: null   # describe blocker if status is "blocked"
notes: string
```

### Reviewer Output

```yaml
task_id: string
verdict: approved | needs_changes
issues:
  - severity: critical | major | minor | nit
    file: src/module.py
    line: 42         # null if not line-specific
    description: string
    suggestion: string
doc_coverage: complete | partial | missing
refactor_needed: false   # true queues a follow-up refactor task after approval
approval: true | false
```

### Planner Output (plan YAML embedded in `.agent/plans/plan_<id>.md`)

```yaml
plan_id: string
title: string
parallel_groups:
  - group_id: "G1"
    tasks:
      - task_id: string
        title: string
        agent: developer
        type: small | refactor
        description: string
        dependencies: []
        inputs: []
        outputs: []

  - group_id: "G_final"
    tasks:
      - task_id: "T_docs"
        title: "Update documentation"
        agent: developer
        type: docs
        description: string
        dependencies: []   # all prior task_ids
        inputs: []         # all output files from prior groups
        outputs:
          - README.md
```

### Status Table (`.agent/status.md`)

```markdown
| task_id | title | agent | status | iteration | last_updated |
|---------|-------|-------|--------|-----------|--------------|
| T001 | Add parser module | developer | done | 1 | 2026-04-01 |
| T002 | Review parser | reviewer | done | 0 | 2026-04-01 |
| T_docs | Update README | developer | in_progress | 1 | 2026-04-01 |
```

Valid status values: `pending`, `in_progress`, `done`, `blocked`, `escalated`

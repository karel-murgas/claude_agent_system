# Project Architecture

## Folder Layout

```
project_root/
├── CLAUDE.md                    # Agent system bootstrap (Claude Code reads this first)
├── decisions.md                 # Architecture Decision Records
├── codebase_map.md              # Live module index
├── README.md                    # Project documentation
├── agent/                       # Agent system definition files (do not modify during tasks)
│   ├── orchestrator.md
│   ├── planner.md
│   ├── developer.md
│   ├── reviewer.md
│   ├── flow.md
│   ├── conventions.md
│   ├── documentation_rules.md
│   └── architecture.md
├── src/
│   ├── __init__.py
│   ├── core/                    # Business logic and domain models
│   │   └── __init__.py
│   ├── features/                # Feature-specific modules
│   │   └── __init__.py
│   └── utils/                   # Shared helpers and utilities
│       └── __init__.py
├── tests/
│   ├── __init__.py
│   └── unit/                    # Unit tests — mirrors src/ structure exactly
│       ├── core/
│       ├── features/
│       └── utils/
├── docs/                        # Big-picture documentation (feature guides, API reference)
└── .agent/                      # Runtime agent artifacts — gitignore this folder
    ├── status.md
    ├── session.md
    ├── plans/
    └── reviews/
```

## Module Placement Rules

### `src/core/`
Domain models, business logic, and core abstractions.
- Data models (dataclasses, Pydantic models)
- Business rules specific to this domain
- Interfaces/protocols that other layers depend on

### `src/features/`
Feature-specific implementations. Each feature gets its own module or subpackage.
- REST API clients for specific services
- File parsers for specific formats
- Feature-level workflows that orchestrate core logic

### `src/utils/`
Shared helpers with no domain knowledge. Used across multiple modules.
- String formatting helpers
- Date/time utilities
- Retry logic, exponential backoff
- Configuration loading helpers
- Generic HTTP wrappers

## Placement Decision Rules

| Question | Placement |
|---|---|
| Contains domain/business logic? | → `core/` |
| Specific to one feature only? | → `features/` |
| Used by 2 or more modules? | → `utils/` |
| Pure infrastructure (logging, HTTP, file I/O)? | → `utils/` |

## Dependency Direction

```
features/ → core/ → utils/
```

This direction is strict. `utils/` must never import from `core/` or `features/`.
`core/` must never import from `features/`. Violations are a critical reviewer issue.

## Test Mirroring Convention

Each source file at `src/X/Y/module.py` has a corresponding test file at
`tests/unit/X/Y/test_module.py`. Create the mirrored directory structure when
adding new source files.

## `__init__.py` Rules

- Declare explicit public exports with `__all__ = [...]`
- No business logic or complex imports
- Only re-export names from submodules
- Keep short — if it grows beyond ~20 lines, the module design is wrong

## When to Create a New Module vs. Extend Existing

| Situation | Action |
|---|---|
| New distinct responsibility | New module |
| Extension of existing logic | Extend existing module |
| File reaches ~300 lines | Split by responsibility into submodules |
| Helper appears in 2+ places | Extract to `utils/` |
| Feature grows to 3+ modules | Promote to a subpackage (directory with `__init__.py`) |

## Naming a Module

Modules are named by their primary responsibility, in `snake_case`.
Avoid catch-all names like `utils.py` or `helpers.py` at the top level — use
subdirectories with specific names instead (e.g., `utils/retry.py`, `utils/formatting.py`).

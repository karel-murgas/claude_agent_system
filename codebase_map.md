# Codebase Map

Live index of all project modules. Updated by Orchestrator after each completed plan.
Used by Planner and Orchestrator for cross-module awareness when routing tasks.

## Format

```yaml
modules:
  - path: src/core/models.py
    purpose: "Domain models for the project"
    public_api:
      - User
      - Config
    dependencies: []

  - path: src/utils/http.py
    purpose: "HTTP client wrapper with retry support"
    public_api:
      - HttpClient
      - retry_request
    dependencies:
      - requests
```

---

```yaml
modules: []
```

*This file starts empty. Orchestrator populates it after the first plan completes.*
*Each entry should reflect the current public API — update when signatures change.*

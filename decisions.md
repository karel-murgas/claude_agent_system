# Architecture Decision Records

An append-only log of significant design decisions made during development.
Read this at the start of every session to understand the project's history and avoid
repeating past mistakes or re-litigating settled decisions.

## Format

```markdown
## D<NNN>: <Title> (YYYY-MM-DD)
**Context:** Why this decision was needed — what problem or constraint prompted it.
**Decision:** What was chosen.
**Alternatives considered:** What was rejected and why.
**Consequences:** What this means going forward — trade-offs and constraints introduced.
```

## Who Writes

Any agent (Developer, Planner, or Orchestrator) when making a non-trivial choice.
The Developer output YAML includes a `decisions` field listing IDs of entries appended.

## Example Entry

---

## D000: Example ADR Format (2026-04-01)
**Context:** Placeholder to demonstrate the ADR format. Delete this entry once real decisions are recorded.
**Decision:** Use Google-style docstrings throughout the project.
**Alternatives considered:** NumPy style (more verbose, better for scientific/numeric APIs but overkill here); reStructuredText (legacy, less readable in source).
**Consequences:** All docstrings must follow Google style. Reviewer checks `doc_coverage` for compliance.

---

<!-- New entries go below this line, incrementing D001, D002, etc. -->

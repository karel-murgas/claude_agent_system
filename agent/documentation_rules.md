# Documentation Rules

## Code-Level Documentation

Developer is responsible for code-level documentation on every task type
(small, large, refactor). This is non-separable from the code itself.

### Docstring Style: Google

All public functions, methods, and classes use Google-style docstrings.

```python
def parse_config(path: Path, strict: bool = False) -> dict[str, Any]:
    """Parse a YAML configuration file.

    Args:
        path: Path to the YAML file.
        strict: If True, raise on unknown keys. Defaults to False.

    Returns:
        Parsed configuration as a dictionary.

    Raises:
        FileNotFoundError: If the file does not exist.
        ValueError: If the YAML is malformed or strict mode rejects unknown keys.

    Example:
        >>> config = parse_config(Path("config.yaml"))
        >>> config["database"]["host"]
        'localhost'
    """
```

### Required Sections

| Section | When required |
|---|---|
| `Args` | Any function with parameters |
| `Returns` | Any function that returns a non-`None` value |
| `Raises` | Any function that raises exceptions |
| `Example` | Complex or non-obvious public APIs |

### Module-Level Docstrings

Every module file must begin with a module docstring:

```python
"""HTTP client utilities for the REST API layer.

Provides `HttpClient` for making authenticated requests and
`retry_request` for exponential-backoff retries.

Typical usage:
    client = HttpClient(base_url="https://api.example.com")
    response = client.get("/users/123")
"""
```

### Class Docstrings

Document the class purpose and key attributes:

```python
class UserCache:
    """In-memory LRU cache for user records.

    Attributes:
        max_size: Maximum number of entries before eviction.
        ttl: Time-to-live in seconds for each entry.
    """
```

### Inline Comments

Use sparingly — only when the **why** is non-obvious from the code itself:

```python
# Use bisect instead of linear scan — list is always sorted after __init__
index = bisect.bisect_left(self._keys, key)
```

Do not write comments that restate what the code does:

```python
# BAD: increment counter
count += 1

# GOOD: cap at max_retries to prevent infinite loops on transient errors
if attempt >= self.max_retries:
    raise MaxRetriesExceeded(...)
```

---

## Big-Picture Documentation

Handled by Developer when dispatched with `type: docs` by Orchestrator.
This task is dispatched after all implementation sub-tasks pass review.

### `README.md` — Required Sections

1. **Project name + one-line description**
2. **Requirements** — Python version, key dependencies
3. **Installation** — setup steps (`pip install`, virtualenv, etc.)
4. **Usage** — minimal working example (runnable code)
5. **Architecture overview** — brief description of `src/` layout
6. **Development** — how to run tests and linting

### `docs/*.md` — When to Create

- **Feature guide**: for each non-trivial feature module — what it does, how to use it
- **API reference**: for public interfaces intended for external callers
- **Design rationale**: for complex design decisions; link to relevant `decisions.md` entries

### Sync Rule

After any code change, the documentation task must verify:
- README examples still execute correctly
- Changed function signatures are reflected in any `docs/` pages
- `docs/` pages referencing modified modules are updated

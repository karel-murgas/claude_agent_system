# Python Conventions

All generated code must follow these conventions. Reference: PEP 8.

## Type Hints

- Mandatory on all public functions and methods (parameters + return type)
- Encouraged on private functions
- Use `from __future__ import annotations` for forward references
- Use `X | None` (Python 3.10+) or `Optional[X]` for older targets

## Naming

| Element | Convention | Example |
|---|---|---|
| Functions, variables | `snake_case` | `parse_config`, `user_id` |
| Classes | `PascalCase` | `UserManager`, `HttpClient` |
| Constants | `UPPER_CASE` | `MAX_RETRIES`, `DEFAULT_TIMEOUT` |
| Private members | leading `_` | `_validate`, `_cache` |
| Modules / files | `snake_case` | `http_client.py`, `data_parser.py` |

## Import Ordering

```python
# 1. Standard library
import os
import sys
from pathlib import Path

# 2. Third-party (blank line separator)
import requests
from pydantic import BaseModel

# 3. Local (blank line separator)
from src.core.models import User
from src.utils.helpers import format_date
```

## Code Structure

- **Single Responsibility**: each function and class does one thing
- **Max function length**: ~50 lines (guideline, not a hard limit)
- **Max file length**: ~300 lines — split into modules when exceeded
- **No circular imports**: dependency direction is `features → core → utils`
- **Reusability**: if logic is used by 2+ modules, extract to `utils/`

## Error Handling

- Raise specific exceptions, never bare `Exception` or `except:`
- Use `except SomeSpecificError:` at minimum
- Document all raised exceptions in docstrings (`Raises` section)

## Testing

- Every public function must have at least one unit test
- Tests live in `tests/unit/` mirroring the `src/` structure
- Test file naming: `test_<module_name>.py`
- Test function naming: `test_<function_name>_<scenario>`
- Use `pytest` as the test runner

## Style Notes

- Use f-strings for formatting (not `.format()` or `%`)
- Prefer `pathlib.Path` over `os.path`
- Use dataclasses or Pydantic for structured data over plain dicts
- Avoid mutable default arguments: `def f(x=None)` not `def f(x=[])`

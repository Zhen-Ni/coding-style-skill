# Python

Authoritative Python rules. When they contradict a general principle in
`../SKILL.md`, this file wins. Rules that `../SKILL.md` already conveys are not
repeated here unless they add language-specific detail.

## Formatting

- Follow **PEP 8**.
- Pass linters such as `flake8` or `ruff` cleanly; keep the code free of the enabled linter's warnings.
- Add `#!/usr/bin/env python3` shebang for executable entry-point scripts.

## Typing

- Provide **complete type annotations** on every function signature where feasible.
- Use `typing.Any` sparingly and document the reason when unavoidable.

## Docstrings

- Use one consistent docstring style: prefer **Google-style**, or fall back to the project's existing style if it already uses one.

## Design

- **Clear boundaries**: declare the public API with `__all__` and keep it small; hide implementation details behind a `_` prefix.

## Tests

- Prefer using standard library `unittest` for testing.

## Project Layout (as the project grows)

- The package name is the library name.
- The package `__init__.py` only re-exports and declares the version, never holds implementation: `from .module import Foo`, `__version__ = ...`.
- Keep `tests/` next to the package, one `test_<module>.py` per module, using `unittest`.
- Put runnable examples in `examples/`.
- Keep `pyproject.toml` and `README` at the root.
- Package only the package directory; exclude tests and examples.

  ```
  <project>/
  ├── <package>/        # one file per concern
  │   ├── __init__.py   # re-export the public API
  │   ├── <module_a>.py
  │   └── <module_b>.py
  ├── tests/            # next to the package, unittest
  │   └── test_*.py
  ├── examples/         # runnable examples
  ├── pyproject.toml
  └── README.md
  ```

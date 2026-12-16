---
name: python-coding-style
description: Project-wide Python coding style and conventions. Use when writing, reviewing, or refactoring Python code.
---

# Python Coding Style

## Formatting

- Follow **PEP 8**.
- Use **ASCII characters only** in source files: identifiers, comments, and string literals stay ASCII. Prose docs may use non-ASCII for readability.
- Pass linters such as `flake8` or `ruff` cleanly; keep the code free of the enabled linter's warnings.
- Add `#!/usr/bin/env python3` shebang for executable entry-point scripts.

## Naming and Comments

- **Names are the best comments**: name for purpose and usage, not implementation.
- A comment must earn its place by adding what the code cannot express — usually the **why** (intent, rationale, gotchas). Drop comments that add nothing: restating what the code plainly does, narrating the obvious, or meta-notes that convey no information. Exception: TODO / ticket-linked markers are acceptable only when they contain actionable information.

## Typing

- Provide **complete type annotations** on every function signature where feasible.
- Use `typing.Any` sparingly and document the reason when unavoidable.

## Docstrings

- Public modules, classes, and functions provide a **Google-style** docstring.
- Document only what is not obvious from the signature: skip the `Args`/`Returns` entry for a parameter whose name and type already say it all, and omit the whole section when nothing needs explaining.

## Design

- **High cohesion**: a module, class, or function does one thing, describable in a single sentence, with all of its members used together.
- **Keep functions short**: generally no longer than one screen (guideline: roughly 40 lines); when one outgrows that, split it by concern into well-named helpers.
- **Low coupling**: inject dependencies through parameters (depend on abstractions, not concrete implementations); cross modules only through public interfaces, never a peer's `_` members.
- **Clear boundaries**: declare the public API with `__all__` and keep it small; hide implementation details behind a `_` prefix.

## Input Validation and Errors

- **Trust the caller by default**; do not validate inputs preemptively. This convention assumes callers are within the same controlled codebase.
- When validation is truly needed, do it **at most once at the public interface**, then trust the input.
- Do not repeat checks internally or add fallbacks for "impossible" cases.
- Use exceptions for real errors, never for normal control flow.

## Tests

- Write tests for core behaviour; every module must cover its main flow. 
- Prefer using standard library `unittest` for testing.

## Project Layout (as the project grows)

- Split modules by concern: one file, one responsibility; the package name is the library name.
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

---
name: coding-style
description: Coding style conventions. Use when writing, reviewing, or refactoring code.
---

# Coding Style

Language-agnostic conventions for coding. Also read the matching language reference if one exists.

When language-specific rules contradict general principles, the language-specific rule takes precedence.

## Language references

- **Python** (`.py`) → `references/python.md`

## Formatting

- Keep source files **ASCII** by default: identifiers and comments stay ASCII; string literals may use non-ASCII where needed (e.g. localization). Prose docs may use non-ASCII for readability.

## Naming and Comments

- **Names are the best comments**: name for purpose and usage, not implementation.
- A comment must earn its place by adding what the code cannot express — usually the **why** (intent, rationale, gotchas). Drop comments that add nothing: restating what the code plainly does, narrating the obvious, or meta-notes that convey no information. Exception: TODO / ticket-linked markers are acceptable only when they contain actionable information.

## Design

- **High cohesion**: a module, type, or function does one thing, describable in a single sentence, with all of its members used together.
- **Keep functions short**: generally no longer than one screen (guideline: roughly 40 lines); when one outgrows that, split it by concern into well-named helpers.
- **Low coupling**: inject dependencies through parameters (depend on abstractions, not concrete implementations); cross modules only through public interfaces, never a peer's private members.
- **Clear boundaries**: declare the public API explicitly and keep it small; hide implementation details.

## Documentation

- Public APIs (modules, types, functions) carry documentation.
- Document only what is not obvious from the signature: skip the entries for a value whose name and type already say it all, and omit the whole section when nothing needs explaining.

## Input Validation and Errors

- **Trust the caller by default**; do not validate inputs preemptively. This convention assumes callers are within the same controlled codebase.
- When validation is truly needed, do it **at most once at the public interface**, then trust the input.
- Do not repeat checks internally or add fallbacks for "impossible" cases.
- Signal errors through the language's error mechanism (exceptions, `Result`, error codes); never overload the normal result path to carry failures.

## Tests

- Write tests for core behaviour; every module must cover its main flow.

## Project Layout

- Split modules by concern: one file, one responsibility.

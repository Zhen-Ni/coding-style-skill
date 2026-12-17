# Rust

Authoritative Rust rules. When they contradict a general principle in
`../SKILL.md`, this file wins. Rules that `../SKILL.md` already conveys are not
repeated here unless they add language-specific detail.

## Toolchain

- For a new crate target the latest edition; in an existing crate keep the
  `edition` declared in its `Cargo.toml`.
- Pass `cargo fmt` and `cargo clippy` cleanly.

## Ownership

- Prefer borrowing over taking ownership.
- Do not `clone` just to appease the borrow checker; clone only when the value
  genuinely must outlive the borrow.

## Error Handling

- Return `Result` instead of panicking; propagate with `?`.
- Define an error type implementing `Debug`, `Display`, and `std::error::Error`;
  reserve `Option` for "no value", not for failure.
- Do not use `unwrap` in general: prefer `?`, or handle the case explicitly.
  Reserve `expect` for a locally obvious invariant, with a message stating it,
  and `panic!` for unreachable states.

## Unsafe

- Prefer safe code; use `unsafe` only when necessary.
- Justify every `unsafe` block with a `// SAFETY:` comment, and isolate it
  behind a small safe wrapper so it does not spread.

## Documentation

- Document public items with `///`, using `# Arguments`, `# Returns`, `# Panics`,
  and `# Examples` sections as needed; examples run as doctests.

## Tests

- Put unit tests in a `#[cfg(test)] mod tests` inside the defining module;
  put integration tests in `tests/`.

---
name: rust-anyhow-typed-error-context
description: Preserve typed Rust errors while adding Anyhow context. Use when optional-file fallback, retry decisions, or diagnostics break after an error is converted to text.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, anyhow, error-handling, diagnostics]
---

# Rust Anyhow Typed Error Context

## When to Use

- An application adds context to an error, then loses its ability to recognize an expected cause.
- Optional configuration should fall back only when its file is absent.
- A wrapper carries a typed error that the reporting or recovery code needs to find.

## Prerequisites

- The source error type and each layer between the failing operation and the caller.
- A documented recovery decision, such as using defaults for a missing optional file.
- The package's resolved Anyhow version and a fixture for both recoverable and nonrecoverable errors.

## 1. Trace the conversion boundary

- Identify the error type at the operation and at the decision point. For I/O, record `io::ErrorKind` and any required platform code.
- Look for `to_string()`, formatting macros, or `Error::msg` used in error mapping. This can preserve the text while discarding the original type.
- Determine which operation the recovery applies to. A missing file from an unrelated later step can require a different outcome.
- Preserve a typed public library error where consumers need an explicit contract. Use Anyhow context at the established application boundary.

## 2. Attach context while keeping the cause

- Use `Context::context` or `with_context` on the typed `Result`. Put operation details in the context and let the original error remain available.
- Use `downcast_ref` for the original type or an attached typed Anyhow context. Match known cases by their discriminants or error kind.
- For an error stored as another error's `source()`, search `error.chain()` for the relevant typed source. Verify the wrapper actually exposes the source.
- Keep the original error when returning a failure. Format messages at the human reporting boundary.

## 3. Verify decisions with structured assertions

- Reproduce the missing error behind formatted text and assert the original typed dispatch no longer applies.
- Add the context without converting the error to text. Assert the same failure now routes to the expected recovery.
- Check a nonrecoverable error that must propagate, such as `PermissionDenied` for an optional file.
- Test additional wrappers when present and verify both the outer operation and the underlying cause remain diagnosable.

## Example

Run [Keep optional-file errors typed](references/keep-optional-file-errors-typed.md). It compares stringified errors, typed context, and source traversal through a custom error wrapper.

## Limitations

- The fixture uses synthetic errors. Actual file permissions, platform error codes, and the caller's fallback behavior need integration tests.
- Generic context describes an operation. Stable library interfaces and portable error classifications may require a dedicated error type.

## Safety and Side Effects

- Run the example in a scratch Cargo project. It writes local build artifacts and uses synthetic errors.
- Confirm what an error permits before broadening a fallback. A fallback can change effective configuration.
- Include only the applicable details when displaying file or request information.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Error diagnostics and analysis](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/error-diagnostics-error-analysis/SKILL.md)
- [Anyhow Context and downcasting](https://docs.rs/anyhow/latest/anyhow/trait.Context.html#effect-on-downcasting)
- [Anyhow Error::chain](https://docs.rs/anyhow/latest/anyhow/struct.Error.html#method.chain)
- [Rust io::ErrorKind](https://doc.rust-lang.org/std/io/enum.ErrorKind.html)

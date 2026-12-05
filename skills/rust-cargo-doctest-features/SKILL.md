---
name: rust-cargo-doctest-features
description: Verify Rust documentation tests for feature-gated APIs. Reproduce a missed failure and run the intended Cargo package and feature combination.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-02"
tags: [rust, cargo, rustdoc, features, testing]
---

# Rust Cargo doctest features

## When to Use

- A Rust library publishes a code example for an API enabled by an optional feature.
- Unit tests or a Cargo `--all-targets` job pass while a documentation example may fail.
- CI needs to verify examples for a supported nondefault feature combination.

## Prerequisites

- Identify the library package, its feature flags, and the public example to exercise.
- Check whether the manifest enables library doctests and which `cfg` conditions control the documented item.
- Record the Cargo commands and feature combinations already used in the repository.

## Workflow

1. **Identify the examples that should run.** Trace the documented item through its `cfg` gates and confirm the minimum supported feature combination. Include dependency features required by the sample.
2. **Check the current test target selection.** Review the actual Cargo arguments and reported test names. `--all-targets` selects libraries, binaries, integration tests, benchmarks, and examples. Library documentation tests are selected separately with `--doc`.
3. **Run the documentation target with the intended features.** Use `cargo test --doc --no-default-features --features <features>` when verifying a nondefault combination. Select the package with `-p` in a workspace. Confirm the expected example ran, including its feature gate.
4. **Repair the failing contract.** Preserve the API's intended behavior. Correct the implementation when a guaranteed example fails, or update the example when the public contract has changed. Rerun the same feature-selected doctest.
5. **Verify both kinds of tests.** Run the repository's unit or integration checks and the matching doctest command. Report the package, feature selection, and observed example results. Keep both commands represented in the applicable CI job when updating its test matrix.

## Example

Run [Exercise the feature-gated doctest](references/run-the-feature-doctest.md). The fixture shows a feature-disabled run and an all-targets run succeeding while the feature-selected doctest catches a formatting regression.

## Limitations

- The fixture covers a library with one optional feature. Test mutually exclusive features in their supported combinations.
- A manifest can disable doctests for a library target. Check that setting if the intended example is missing.
- The fixture verifies host tests. Target-specific examples require the applicable toolchain and execution environment.

## Safety and Side Effects

- Run the example in an isolated Cargo project. Cargo creates local build artifacts.
- Verify an example against its supported public API and environment before adding it to CI.
- Keep test features and any external test dependencies aligned with the rest of the repository's supported matrix.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [Cargo test target selection](https://doc.rust-lang.org/cargo/commands/cargo-test.html#target-selection)
- [Rustdoc documentation tests](https://doc.rust-lang.org/rustdoc/write-documentation/documentation-tests.html)

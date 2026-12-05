---
name: rust-proptest-regression-replay
description: Reproduce a Rust Proptest failure from its persisted seed. Verify replay in a fresh process and preserve a concrete regression across strategy changes.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, proptest, testing, reproducibility, ci]
---

# Rust Proptest regression replay

## When to Use

- A Proptest failure appeared in CI and cannot be reproduced from a new random run.
- A test saves a seed and needs proof that a fresh process reads it from the expected file.
- A generator or dependency change needs to preserve the exact behavior of a known regression.

## Prerequisites

- Obtain the failing test command, package, resolved Proptest version, active features, and strategy.
- Identify the failure-persistence backend and the path it resolves in CI and on the local machine.
- Obtain the persisted seed and the printed shrunk input, if available.

## Workflow

1. **Keep the failure evidence.** Save the test name, resolved runner configuration, strategy, property assertion, and shrunk input. Locate the seed file that Proptest actually wrote. The default file backend usually uses `proptest-regressions` alongside the source tree.
2. **Reproduce from the saved seed.** Run the same property and strategy in a fresh process with the saved file in its expected location. Verify that the property executes and reproduces the reported failure. When diagnosing Proptest 1.12.0, setting `Config::cases` to zero in a separate replay fixture excludes fresh cases while still exercising persisted failures.
3. **Correct the underlying behavior.** Keep the property and strategy stable for the before-and-after comparison. Run the persisted replay again and verify the expected property ran and passed. Restore the project's normal random case count for its regular suite.
4. **Preserve exact regression inputs.** A saved seed recreates inputs through the current generator and RNG. Add a named test with the actual shrunk or representative boundary input if that exact behavior must survive a strategy change. Follow the repository's convention for sharing the seed file with CI.
5. **Verify ordinary CI discovery.** Confirm the intended package and feature combination reads the persistence file in its normal working directory. Keep randomized coverage for inputs beyond the saved regression.

## Example

Run [Replay a saved failure](references/replay-a-saved-failure.md). It discovers a rounding bug, reproduces it in a separate process with zero new cases, and verifies the original persisted case after fixing the arithmetic.

## Limitations

- A change to the strategy or RNG can make the same seed produce different inputs. Recheck old cases when upgrading or restructuring generators.
- The fixture uses a single file path and one property. Similar tests can share the backend under the runner's default persistence layout.
- A successful replay checks saved seeds. Run the normal randomized suite for broader coverage.

## Safety and Side Effects

- Use a scratch Cargo project. The example writes a local seed file and build artifacts.
- Use synthetic generated values because persistence comments or test logs may include the shrunk input.
- Check the backend and working directory before changing where the repository stores generated regression files.

## Related Skills and Documentation

- [Property-based testing](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/property-based-testing/SKILL.md)
- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Proptest failure persistence](https://proptest-rs.github.io/proptest/proptest/failure-persistence.html)
- [Proptest runner configuration](https://docs.rs/proptest/latest/proptest/test_runner/struct.Config.html)
- [Proptest file persistence modes](https://docs.rs/proptest/latest/proptest/test_runner/enum.FileFailurePersistence.html)

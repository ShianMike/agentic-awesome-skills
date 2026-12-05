---
name: rust-cargo-workspace-lint-inheritance
description: Verify Cargo workspace lint inheritance and package selection. Catch a workspace member that still warns while the root declares a denied lint.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-03"
author: ShianMike
tags: [rust, cargo, workspace, lints, ci]
---

# Rust Cargo workspace lint inheritance

## When to Use

- A Rust workspace declares a lint as `deny` but one member still reports it as a warning.
- `cargo check` at a workspace root passes and a utility or example fails when built directly.
- A new workspace member needs to inherit the existing lint policy and be included in the team's checks.

## Prerequisites

- Locate the root manifest, affected member manifest, and actual CI or developer check command.
- Check the toolchain used in CI. Cargo supports workspace lint inheritance from Rust 1.74.
- Identify which package and target contain the expected diagnostic. Note how the workspace sets default members.

## 1. Check package selection and lint inheritance

1. Run the check with the same directory and package flags as CI. At a workspace root, `default-members` can make a plain Cargo invocation check only part of the workspace.
2. Run `cargo check -p <member>` for the affected package and `cargo check --workspace` when the gate needs to cover all members.
3. Read the member manifest. The root's `[workspace.lints]` defines the policy. The inheriting package must opt in with `[lints]` and `workspace = true`.
4. Check that the lint applies to the target and tool selected. Rust and Clippy diagnostics appear through their respective commands. Feature-gated targets may require another invocation.

## 2. Restore the intended policy without masking the diagnostic

- Opt in on the affected member after reviewing its existing local lint table. Cargo does not merge a member's own manifest lint entries with inherited settings in that table.
- If a member previously had its own policy, decide whether the shared workspace or a scoped Rust attribute should hold each intentional exception. Preserve the team's expected enforcement.
- Run the check with a known violation while the member inherits. Confirm the compiler reports the intended lint as an error for that package.
- Fix the underlying behavior and keep the inherited policy active. Use a focused test when handling a lint changes the way an error or return value reaches a caller.

## 3. Verify that the gate checks the intended packages

1. Compare the same controlled diagnostic before and after opt-in. Inspect Cargo JSON messages for package or target, lint code, and severity.
2. Confirm that the root default selection and the explicit workspace check cover the intended packages.
3. Run the corrected member with the real workspace gate. Exercise relevant target and feature combinations as required by the repository.
4. Record both the failing and passing commands so a later manifest or CI change can recheck scope and enforcement.

## Example

[Check the member that missed policy](references/check-the-member-that-missed-policy.md) uses a virtual Cargo workspace with one default member. The other member initially warns about an ignored result. After opt-in, the same line fails the check. Returning the parse result restores the workspace check and preserves errors.

## Limitations

- The fixture tests one rustc lint in two workspace libraries. It does not exercise Clippy, alternate feature sets, build scripts, or compilation of dependencies outside the workspace.
- A successful command covers only the packages, targets, and tool that were selected.
- Check the project's minimum supported toolchain before introducing inheritable lint configuration.

## Safety and Side Effects

Run the example in a scratch workspace. Adding inheritance can surface existing errors in a real package. Use the relevant diagnostics and behavior tests before changing exemptions or weakening the root policy.

## Related Skills and Documentation

- [Rust Cargo Feature Unification](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-cargo-feature-unification/SKILL.md) covers a related workspace-versus-package build distinction.
- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md) covers general Rust engineering.
- [Cargo workspace lints and member selection](https://doc.rust-lang.org/cargo/reference/workspaces.html#the-lints-table) and [Cargo check package selection](https://doc.rust-lang.org/cargo/commands/cargo-check.html#package-selection) describe the relevant configuration.

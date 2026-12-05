---
name: rust-cargo-duplicate-crate-types
description: Resolve Rust type mismatches caused by duplicate Cargo crate instances. Trace versioned dependency edges and align the crate at a shared public type boundary.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, cargo, dependencies, types, semver]
---

# Rust Cargo Duplicate Crate Types

## When to Use

- Rust reports a type mismatch even though the expected and received types have the same name.
- A producer exposes a type from one version of a dependency and a consumer imports it from another.
- An upgrade introduces duplicate dependency versions at an API boundary.

## Prerequisites

- The failing Cargo command and its package, target, and feature flags.
- Access to the producer and consumer manifests and the resolved lockfile.
- A small consumer that passes the producer's value through the failing call.

## 1. Identify the two resolved crate instances

- Read the compiler spans at the point where a value crosses the boundary. Identify the crate that defines the type on each side.
- Run `cargo tree --locked --duplicates` with the relevant build scope. Follow both paths with a version-qualified inverse query such as `cargo tree --locked -i record-types@1.0.0`.
- Inspect `cargo metadata --format-version 1 --locked` for package IDs and edges when version alone leaves the source ambiguous. A registry, Git, and path declaration can resolve to different package instances.
- Confirm that both edges reach the failing compilation. A whole-workspace graph can also show duplicates used by unrelated packages or targets.

## 2. Align the shared public type

- Identify the canonical version from the public API and supported dependency constraints.
- Align the relevant producer and consumer dependencies when their requirements are compatible. A workspace dependency can keep participating members on the same declaration.
- If both versions must coexist, resolve the boundary explicitly. Use a producer-provided re-export when it expresses the contract, or convert through fields that the API supports.
- Treat major-version alignment as a compatibility change and check the callers. Record the manifest and lockfile changes required by the resolution.

## 3. Verify the dependency graph and consumer

- Rerun the same compiler command and the lowest-level caller that passes the shared type.
- Use Cargo's JSON metadata to assert the intended resolved package instances. Keep intentionally independent versions covered by their own tests.
- Add a check for the application's release target or feature selection if it can resolve different edges.
- Verify an actual value through the shared API so an unrelated compile-only path cannot hide the mismatch.

## Example

Run [Reconcile a shared record type](references/reconcile-a-shared-record-type.md). Two local dependency versions define the same struct. The consumer fails until its dependency edge resolves to the producer's version.

## Limitations

- Cargo can compile multiple versions in a single graph. A duplicate is actionable here when a common type crosses a boundary.
- The fixture uses local path packages. Upstream release constraints, incompatible features, and cross-target resolution need separate checks in a real workspace.

## Safety and Side Effects

- Run the example in an empty scratch directory. It writes Cargo manifests, source, a lockfile, and build artifacts.
- When applying the workflow to a real package, inspect lockfile changes and preserve unrelated dependency versions where possible.

## Related Skills and Documentation

- [Rust Cargo feature unification](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-cargo-feature-unification/SKILL.md)
- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Cargo resolver version-incompatibility hazards](https://doc.rust-lang.org/cargo/reference/resolver.html#version-incompatibility-hazards)
- [Cargo tree](https://doc.rust-lang.org/cargo/commands/cargo-tree.html)
- [Cargo metadata](https://doc.rust-lang.org/cargo/commands/cargo-metadata.html)
- [Cargo package ID specifications](https://doc.rust-lang.org/cargo/reference/pkgid-spec.html)

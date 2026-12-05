---
name: rust-derive-clone-bounds
description: Repair Rust Clone derives that impose an unnecessary bound on a generic payload. Verify a manual implementation against concrete and trait-object handles.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-02"
tags: [rust, generics, clone, arc, traits]
---

# Rust Clone derives and generic bounds

## When to Use

- A generic wrapper contains a clonable handle such as `Arc<T>` and fails to implement `Clone` for a payload that lacks `Clone`.
- A public handle can hold a trait object and should support cloning that handle.
- A compiler diagnostic points to a bound introduced by `#[derive(Clone)]`.

## Prerequisites

- Identify the specific wrapper and the calling code that needs an owned clone.
- Check the existing clone contract for each field, including whether a clone shares the payload.
- Choose a concrete payload without a `Clone` implementation. Include a trait object if the wrapper supports unsized payloads.

## Workflow

1. **Reproduce the bound.** Compile a concrete call and assign the result to the expected owned wrapper type. A bound failure can otherwise be obscured by a method call that copies a reference. Save the diagnostic and its source span.
2. **Find the operations that require each bound.** Check the public type declaration and every field's clone operation. `Arc::clone` increments ownership of the existing allocation, so it is available for payloads that lack `Clone`. A payload stored directly will generally need its own `Clone` implementation.
3. **Implement field-wise cloning.** Replace `#[derive(Clone)]` for the wrapper with a manual implementation whose bounds match the operations in its method body. Forward any required lifetime, type, const, or `where` constraints. Preserve `T: ?Sized` when the wrapper accepts trait objects.
4. **Exercise the owned clone and its semantics.** Compile the original consumer case. For a shared handle, verify identity with `Arc::ptr_eq` and check the value through the clone. For other fields, verify the behavior callers relied on under the previous derive.
5. **Validate the normal API.** Run the owning package's tests and the downstream target that failed. Review feature-specific fields, public constraints, and existing trait implementations when the wrapper has several configurations.

## Example

The [shared handle fixture](references/clone-shared-handle.md) shows the derived implementation rejecting a concrete payload and a trait object, then verifies owned clones of both handles with the same underlying allocations.

## Limitations

- This worked example uses a wrapper with one field and the standard-library `Arc`. Multi-field wrappers need a field-by-field review.
- A handle clone retains the existing allocation. Callers that need a new payload require a separate copy operation with its own bounds.
- A manual implementation needs review when fields change or features add different fields.

## Safety and Side Effects

- Compile the example in a scratch directory. The test run writes a local executable.
- Keep the existing access and mutation semantics of shared data. Confirm the clone owns the handle for as long as consumers expect.
- Check downstream users if the wrapper is public. Other trait bounds in the public type may still constrain the same payload.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [Rust Clone and manual implementations](https://doc.rust-lang.org/std/clone/trait.Clone.html#how-can-i-implement-clone)
- [Cloning Arc references](https://doc.rust-lang.org/std/sync/struct.Arc.html#cloning-references)

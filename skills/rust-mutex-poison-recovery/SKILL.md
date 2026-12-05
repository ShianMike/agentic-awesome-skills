---
name: rust-mutex-poison-recovery
description: Recover a poisoned Rust Mutex after validating its guarded state. Reproduce a partial update and clear poison only after a verified repair.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, mutex, concurrency, recovery, testing]
---

# Rust mutex poison recovery

## When to Use

- A Rust thread panics while holding a standard-library mutex and leaves a partially updated value.
- Code calls `PoisonError::into_inner` and continues with a state that may violate an invariant.
- A recovery path needs to restore verified state or report an explicit failure before normal access resumes.

## Prerequisites

- Identify the mutex, guarded data, and application invariant.
- Find an independent source of valid state if the interrupted value cannot be verified.
- Use Rust 1.77 or later for `Mutex::clear_poison` and a fixture built with unwinding enabled.

## Workflow

1. **Reproduce the interrupted update.** In a local worker, update only part of an invariant and panic while the guard is live. Join the worker, acquire the poisoned mutex, and inspect the exact state returned with its guard.
2. **Treat the poisoned guard as pending recovery.** `PoisonError::into_inner` gives access to the guard. Validate its data before it reaches normal callers. Check how the application handles a panicked worker and poisoned state.
3. **Restore and verify under the guard.** If the data is invalid, restore a trusted checkpoint or run an application-defined repair. Verify the invariant and call `Mutex::clear_poison` while still holding the guard. When no valid repair is available, return a recovery error and leave the mutex poisoned.
4. **Test successful repair and refusal.** Assert that the partially updated value violates the invariant. Verify that a later normal acquisition sees the repaired value. Test missing or invalid recovery data and check that a later acquisition still reports poison.
5. **Validate real recovery and publication.** Check which other resources a failed operation can change. Preserve replay or reconciliation requirements for database, file, and external effects.

## Example

Run [Restore the guarded invariant](references/restore-the-guarded-invariant.md). A worker fails between debiting and crediting two bins. The fixture detects the partial state, restores a known-good snapshot, and verifies that invalid recovery data leaves poison in place.

## Limitations

- The fixture uses one standard-library mutex and an in-memory checkpoint. Async locks and persistent state have their own recovery contracts.
- Poisoning is advisory. Test or enforce the invariant where correctness depends on it.
- The example exercises unwinding after a worker panic. An aborting process needs a separate restart and recovery path.

## Safety and Side Effects

- Run the example in a scratch directory. It creates a local test executable and panics only in its synthetic worker.
- Review the trust and freshness of a recovery snapshot before using it to replace guarded data.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [Rust mutex poisoning](https://doc.rust-lang.org/std/sync/struct.Mutex.html#poisoning)
- [Mutex::clear_poison](https://doc.rust-lang.org/std/sync/struct.Mutex.html#method.clear_poison)
- [PoisonError::into_inner](https://doc.rust-lang.org/std/sync/struct.PoisonError.html#method.into_inner)

---
name: rust-atomic-update-retries
description: Prevent duplicate side effects when a Rust atomic update retries its closure. Test a competing write and notify only after the conditional update succeeds.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, atomics, concurrency, retry, testing]
---

# Rust atomic update retries

## When to Use

- A Rust `try_update` or `fetch_update` closure emits a metric, log, notification, or write tied to a successful update.
- An effect repeats under contention even though the atomic value changes once for the caller.
- A conditional update can fail after an earlier closure invocation already emitted its effect.

## Prerequisites

- Identify the atomic state, its success and failure orderings, and the meaning of its result.
- Check which Rust toolchain the project supports. The example uses `try_update` on Rust 1.99.1. Older code can use its former name, `fetch_update`.
- Find which effects count update attempts and which should occur only on success.

## Workflow

1. **Reproduce a changed candidate.** Pause the closure after it observes the original value and let another writer update the same atomic. Resume the closure and record its invocations, returned result, stored value, and effects.
2. **Keep the update computation repeatable.** The operation may evaluate the closure again after a concurrent write. Return `Some(new_value)` to propose a change or `None` when the condition disallows it. Keep effects tied to successful state changes outside the closure.
3. **Emit consistently with the result.** Use the `Ok(previous)` or `Err(observed)` outcome to decide how the application reports success or refusal. Derive event data from the returned value and the same calculation used for the proposal, when applicable.
4. **Preserve synchronization.** Check what the atomic synchronizes beyond its own counter. Preserve the project's success and failure ordering policy. The example uses relaxed ordering for a standalone count with separate channels coordinating the test.
5. **Verify retry and refusal.** Assert that a forced retry emits one success effect. Add a competing write that makes the predicate fail and assert the caller emits zero success effects and leaves the state at the peer's value.

## Example

Run [Notify after the atomic update](references/notify-after-the-atomic-update.md). A competing writer forces an extra update attempt. The fixture shows duplicate notification counts inside the closure, then verifies one notification on success and zero on refusal.

## Limitations

- The fixture uses an in-memory atomic and a notification counter. Real notification delivery and atomic state updates can have separate failure and ordering behavior.
- This checks closure retry semantics. Applications using several atomics or publishing other shared data need a separate synchronization test.
- New code targeting Rust versions before 1.95 uses the available API for its toolchain.

## Safety and Side Effects

- Run the example in a scratch directory. Compiling it writes one executable and the fixture starts only local threads.
- Keep waits and testing hooks confined to the fixture. Production update closures should do bounded work because they may be re-evaluated.
- Check the application contract when moving visible effects across an atomic commit boundary.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [Rust atomic integers and update APIs](https://doc.rust-lang.org/std/sync/atomic/struct.Atomic.html)
- [Rust memory orderings](https://doc.rust-lang.org/std/sync/atomic/enum.Ordering.html)

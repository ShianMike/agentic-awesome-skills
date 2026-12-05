---
name: rust-tokio-oncecell-cancellation
description: Handle retries after Tokio OnceCell initialization is cancelled. Verify that a repeated initializer can reuse a completed write and publish the cached value.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-02"
tags: [rust, tokio, oncecell, cancellation, testing]
---

# Rust Tokio OnceCell initialization cancellation

## When to Use

- A request deadline cancels a `tokio::sync::OnceCell::get_or_init` call during initialization.
- A later call repeats an external write that the first initializer already completed.
- A startup path needs proof that retries publish the same resource and that subsequent reads use the cached value.

## Prerequisites

- Identify which task owns the active initialization and which events can cancel it.
- Trace the first durable or externally visible effect and the later point where the future returns the value to the cell.
- Find the resource identifier and the authority that can atomically create or look it up.

## Workflow

1. **Reproduce the cancellation window.** In a local fixture, finish a synthetic write, then suspend before returning the value from the initializer. Cancel that attempt through the same timeout or task boundary used by callers. Verify the effect occurred and the cell is still empty.
2. **Observe the retry.** Call `get_or_init` again and check the initializer attempt count. A cancelled attempt can be retried because the successful value was never stored. Check which external effects can run again in that retry.
3. **Make repeated effects safe.** Reuse the same logical operation or resource key across attempts. Use the underlying system's atomic create-or-read or idempotency mechanism, and build the value from its actual result. Check how the application handles a write whose completion is uncertain.
4. **Verify completion and caching.** Assert that the second attempt returns the intended value, the external resource count matches the policy, and a later read uses the stored value without invoking an initializer again.
5. **Check the production boundary.** Exercise the real persistence or remote client with a controlled failure where supported. Verify concurrent waiters and preserve the application's deadline, error, and cleanup behavior.

## Example

Run [Retry a cancelled initializer](references/retry-a-cancelled-initializer.md). A paused clock cancels the first initializer after an in-memory write. The fixture observes two writes from an unconditional initializer and one write from the keyed implementation, with both paths completing on the second attempt.

## Limitations

- The fixture uses one current-thread runtime and a simulated resource store. Remote durability, concurrency, and uncertain acknowledgements need tests at the corresponding boundaries.
- The example exercises cancellation. Initializer panics and failures from `get_or_try_init` need their own tests when callers rely on them.
- A shared cell caches its value within the process. External deduplication must cover the authority that receives the write.

## Safety and Side Effects

- Run the example in a scratch Cargo project. It uses synthetic writes and creates local build artifacts.
- Use a stable key derived from the actual resource contract. Reusing the same key across unrelated operations can merge their writes.
- Review any cleanup or retry changes against callers that read the resource after initialization.

## Related Skills and Documentation

- [Rust async patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-async-patterns/SKILL.md)
- [Tokio cancellation-safe I/O](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-tokio-cancellation-safe-io/SKILL.md)
- [Tokio OnceCell::get_or_init](https://docs.rs/tokio/latest/tokio/sync/struct.OnceCell.html#method.get_or_init)
- [Tokio timeout](https://docs.rs/tokio/latest/tokio/time/fn.timeout.html)

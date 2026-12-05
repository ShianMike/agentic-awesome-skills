---
name: rust-tokio-rwlock-nested-reads
description: Diagnose nested Tokio RwLock reads that stall behind a queued writer. Pass existing protected data to helpers and verify progress without scheduling delays.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-03"
author: ShianMike
tags: [rust, tokio, rwlock, fairness, concurrency]
---

# Rust Tokio RwLock nested reads

## When to Use

- A Tokio task can read shared state when idle and stalls when a writer waits.
- A helper takes a read lock while its caller already holds one on the same `RwLock`.
- A Rust code path needs one coherent read and a writer that can proceed when it finishes.

## Prerequisites

- Confirm the lock is `tokio::sync::RwLock` and identify its owner. Other lock types can have different policies.
- Trace guard lifetime through the call chain, especially nested async helpers that acquire locks through shared state.
- Use the project's resolved Tokio version. The fixture uses Tokio 1.54.1.

## 1. Identify the dependency among the guards

1. Locate an outer read guard and any helper that requests a read on the same lock before the guard is released.
2. Tokio applies a write-preferring queue. A reader arriving after a queued writer waits for that writer even while an earlier reader remains active.
3. Check what the writer needs to proceed. If the outer guard stays alive while its caller waits on the nested reader, each path can wait on another.
4. Reproduce the contested condition explicitly. An uncontended read path can run successfully and miss the defect.

## 2. Reuse or release the existing read

- When a helper needs data from the same revision, pass a reference from the existing guard or compute a small owned snapshot inside its scope.
- Release the guard before long async work or before requesting a new observation that may see a different revision. Recheck assumptions after reacquiring the lock if subsequent decisions depend on the latest value.
- Avoid adding a retry loop around a nested acquisition while the outer guard is alive. The queued writer still needs the outer reader to release.
- Keep lock ordering and cross-lock dependencies explicit if the helper needs more than one state object.

## 3. Verify the contested read and writer progress

1. Hold the first read guard. Poll a writer once and keep its future alive so its request remains queued.
2. Poll a nested read to observe that it remains pending without letting a fixture hang. Use the real Tokio lock.
3. Verify the helper can use data from the original reader. Release it, let the writer update the state, and check that a fresh read observes the new value.
4. Exercise the real handler or service if the lock is hidden behind helper methods. Report the ordering condition and observed values.

## Example

[Observe a queued writer](references/observe-a-queued-writer.md) checks the nested read and then replaces its acquisition with a reference to data protected by the original guard. The writer can run after that guard is released.

## Limitations

- The example uses a single-threaded runtime with explicit future polls. It does not measure lock fairness, latency under load, or behavior across multiple locks.
- This fixes nested reads of the same lock. An actual write after a read needs a separate design that validates the state when the write guard is acquired.
- A cloned snapshot can stay coherent while becoming older than the current lock contents. Verify which observation the caller needs.

## Safety and Side Effects

The fixture uses one in-memory value. Exercise a stalled path in a bounded local test and keep test-only future polling out of production code.

## Related Skills and Documentation

- [Rust Async Patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-async-patterns/SKILL.md) covers broader async Rust workflows.
- [Memory Safety Patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/memory-safety-patterns/SKILL.md) shows guard ownership for synchronous Rust locks.
- [Tokio RwLock](https://docs.rs/tokio/latest/tokio/sync/struct.RwLock.html#method.read) documents reader and writer queue behavior.

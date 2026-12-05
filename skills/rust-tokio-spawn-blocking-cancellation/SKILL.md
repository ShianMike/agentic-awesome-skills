---
name: rust-tokio-spawn-blocking-cancellation
description: Handle Tokio spawn_blocking work that keeps running after abort. Verify cooperative stopping, retained permits, and completion reporting.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, tokio, blocking, cancellation, testing]
---

# Rust Tokio blocking task cancellation

## When to Use

- A deadline ends the caller's wait while an already-started `spawn_blocking` closure continues.
- The caller drops a resource guard before its worker has finished using the resource.
- Shutdown or retry depends on whether a blocking operation completed or stopped at an agreed checkpoint.

## Prerequisites

- Locate the spawn site, the owning task or supervisor, and the handle lifetime.
- Identify the blocking operations, their duration bounds, and available cancellation points.
- Find which resource permits or other guards must span the entire worker lifetime.

## Workflow

1. **Reproduce after the work starts.** Have the blocking closure acknowledge startup and pause at a controlled checkpoint. Call `JoinHandle::abort` after acknowledgement, release the checkpoint, and observe the closure's outcome. A running blocking closure continues after abort.
2. **Keep the stop signal with the worker.** Give the worker a shared stop flag or a cancellation channel. Check it at safe boundaries between units of work, and use the blocking API's own timeout or cancellation support when provided.
3. **Keep resource accounting tied to execution.** Move an owned semaphore permit or equivalent guard into the closure if it accounts for the blocking operation. Hold it until the closure exits. Track any handle whose operation must be joined during shutdown.
4. **Distinguish a returned timeout from confirmed worker completion.** If a caller can return early, retain a completion path under the application's ownership policy. Verify cleanup before retrying an externally visible operation, including the case where a stop signal arrives during that operation.
5. **Verify both outcomes and progress.** Assert that abort alone permits the running operation to complete, a cooperative signal at the test checkpoint suppresses the subsequent action, and the permit returns only after the worker exits.

## Example

Run [Stop at a blocking checkpoint](references/stop-at-a-blocking-checkpoint.md). The first test path writes after abort. The cooperative path observes a stop flag and exits at a checkpoint. Both paths keep a permit through worker completion.

## Limitations

- A cooperative flag is observed only at checkpoints. Cancellation during a blocking call depends on the call's API, deadline, or isolation boundary.
- The fixture confirms stopping before a synthetic write. A real write that may already have committed needs its own retry or reconciliation policy.
- The example begins after the closure starts. Tokio can sometimes prevent a queued closure from starting.

## Safety and Side Effects

- Run the example in a scratch Cargo project. It starts local worker threads and writes build artifacts.
- Keep shutdown deadlines and resource bounds aligned with the operations that continue after the caller returns.
- Verify real side effects through an authorized test path before changing timeouts or retries.

## Related Skills and Documentation

- [Rust async patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-async-patterns/SKILL.md)
- [Tokio cancellation-safe I/O](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-tokio-cancellation-safe-io/SKILL.md)
- [Tokio spawn_blocking](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html)
- [Tokio JoinHandle::abort](https://docs.rs/tokio/latest/tokio/task/struct.JoinHandle.html#method.abort)

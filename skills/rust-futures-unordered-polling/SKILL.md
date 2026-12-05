---
name: rust-futures-unordered-polling
description: Fix Rust FuturesUnordered queues that stall after push. Identify who polls queued futures and verify progress while awaiting a dependent signal.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-02"
tags: [rust, futures, async, polling, testing]
---

# Rust FuturesUnordered polling

## When to Use

- Code pushes a Rust future into `FuturesUnordered` and awaits a signal that the future must send.
- A command loop keeps accepting work while completion events never appear.
- A queue mixes assumptions about lazily polled futures and independently scheduled task handles.

## Prerequisites

- Identify what the queue stores and where the code polls `next` or `poll_next`.
- Trace what must happen before each awaited channel, lock, or completion becomes ready.
- Use a deterministic test with a bounded await. The example uses a paused Tokio clock on a current-thread runtime.

## Workflow

1. **Record the stalled dependency.** Find the future that produces the awaited signal. Check whether it remains queued and whether the owner polls the stream while waiting.
2. **Reproduce progress before applying the fix.** Queue a future that sends an acknowledgement during its first execution. Bound the acknowledgement wait. A populated `FuturesUnordered` can remain idle after `push` until the owner polls the stream.
3. **Keep driving the set.** For a coupled await, poll the signal and the stream together. In a command loop, include a completion branch in the same selection loop that accepts new work. Handle an empty set and a closed input source so the loop can wait for new work or drain remaining completions.
4. **Choose ownership deliberately.** If callers need work to start independently of the queue, spawn it under the application's task ownership policy and use queued join handles to observe completion. Check cancellation, errors, and shutdown for those tasks.
5. **Verify the result and the shutdown path.** Assert the signal and job result both arrive while progress is driven. Where relevant, start with an empty queue, close the input while work is pending, and check that every expected result is collected.

## Example

Run [Drive queued futures](references/drive-queued-futures.md). It reproduces a timeout while the queue is populated and demonstrates that polling the stream alongside its dependent signal completes both.

## Limitations

- The fixture uses one job and one acknowledgement. Test scheduling, fairness, and bounded concurrency in the application's actual request loop.
- The stream can yield results out of submission order. Workflows that require input order need an explicit ordering policy.
- Progress observed with Tokio's paused test clock verifies the polling relationship. Use the application's runtime if measuring latency.

## Safety and Side Effects

- Run the example in a scratch project. Cargo writes local artifacts and the fixture uses only a local channel.
- Keep the existing cancellation and error handling when moving futures between a local stream and spawned tasks.
- Review the application's concurrency limit before making progress reachable for a previously idle queue.

## Related Skills and Documentation

- [Rust async patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-async-patterns/SKILL.md)
- [Tokio cancellation-safe I/O](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-tokio-cancellation-safe-io/SKILL.md)
- [FuturesUnordered::push](https://docs.rs/futures-util/latest/futures_util/stream/struct.FuturesUnordered.html#method.push)
- [Tokio's paused clock](https://docs.rs/tokio/latest/tokio/time/fn.pause.html)

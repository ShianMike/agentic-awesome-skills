---
name: rust-vec-drain-fallible-queue
description: Preserve pending Rust queue items when processing fails mid-batch. Reproduce Vec::drain loss and remove items only after acceptance.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, collections, vecdeque, retries, testing]
---

# Rust fallible queue draining

## When to Use

- A Rust loop uses `Vec::drain` and returns early on a failed submission.
- An in-memory retry queue loses the current item and work that was never attempted.
- Successfully submitted items must leave the queue while rejected items stay in order.

## Prerequisites

- Identify the queue type, the fallible call, and the boundary that means an item was accepted.
- Confirm the retry policy, especially whether the sink can report failure after accepting an item.
- Prepare a fixture that accepts one item and rejects a later one before any effect for that item.

## Workflow

1. **Reproduce the early return.** Drain a pending range and stop after a controlled failure. Record accepted IDs and the remaining queue. Dropping the draining iterator also drops unconsumed elements in its removed range.
2. **Keep ownership through the fallible step.** For FIFO processing, inspect the next item through `VecDeque::front`, submit it, and use `pop_front` only after success. If a sink takes ownership, use its return or acknowledgement contract to recover an unsent item.
3. **Check the acknowledgement boundary.** Preserve the queue when a known rejection occurs before acceptance. If the result can be uncertain, resolve it according to the sink's idempotency or reconciliation policy before retrying.
4. **Verify ordering and exact effects.** Force a failure in the middle. Assert the accepted prefix, rejected item, and unattempted tail. Clear the failure, retry, and verify complete ordered delivery with no duplicate success.
5. **Run the real consumer path.** Test an empty queue, an initial failure, and normal completion where applicable. Confirm locking or task ownership prevents simultaneous consumers from processing the same front item.

## Example

Run [Preserve the retry tail](references/preserve-the-retry-tail.md). An early return drops the entire drained range. The corrected queue retains both pending items and retries them in their original order.

## Limitations

- The fixture uses one worker and an in-memory queue. It needs a persistence mechanism if queued work must survive process failure.
- The fixture rejects an item before the sink accepts it. Ambiguous outcomes and external delivery need their own tests.
- The example uses FIFO ordering. Other queue contracts need an equivalent acceptance boundary.

## Safety and Side Effects

- Run the example in a scratch directory. It builds a local executable and submits only synthetic IDs to an in-memory sink.
- Check the effects of retrying a partially completed item before applying this pattern to a real submission path.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [Vec::drain](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.drain)
- [VecDeque::front](https://doc.rust-lang.org/std/collections/struct.VecDeque.html#method.front)
- [VecDeque::pop_front](https://doc.rust-lang.org/std/collections/struct.VecDeque.html#method.pop_front)

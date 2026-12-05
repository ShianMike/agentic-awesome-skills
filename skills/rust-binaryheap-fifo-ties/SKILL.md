---
name: rust-binaryheap-fifo-ties
description: Preserve FIFO order within equal-priority Rust BinaryHeap entries. Test the complete heap key so label sorting and reversed arrival order stay visible.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-03"
author: ShianMike
tags: [rust, binary-heap, priority-queue, fifo, ordering]
---

# Rust BinaryHeap FIFO tie-breaking

## When to Use

- Equal-priority jobs leave a Rust priority queue in label order or reverse arrival order.
- A Rust scheduler uses a `BinaryHeap` and needs a reproducible tie-break policy.
- An existing max-heap or min-priority queue gets a sequence field and changes dispatch order.

## Prerequisites

- Locate the heap entry type, its comparison rules, and the consumer's dequeue operation.
- Confirm which priority direction is required and where the application defines arrival.
- Make the test use payloads whose lexical order differs from arrival.

## 1. Trace the complete comparison key

1. Read the actual key or `Ord` implementation. Rust's `BinaryHeap` pops the greatest item under its ordering.
2. When using tuples, inspect every field that can break a tie. `(Reverse(priority), label)` makes a payload label decide among equal priorities.
3. Identify the intended direction for the arrival field. Reversing the priority while comparing arrival in its original direction makes a max-heap prefer the newest arrival.
4. Check that the consumer calls `pop` or uses an explicitly ordered interface. The ordinary heap iterator visits its internal storage in arbitrary order.

## 2. Encode the application's tie-break policy

- Assign a unique increasing sequence at the enqueue boundary. For smaller numeric priority first and smaller arrival sequence first, use `Reverse((priority, arrival))` as the ordered key.
- For other policies, choose the direction for each key component deliberately. Keep unrelated payload data out of the decision.
- A tuple can hold an ordered key and a comparable payload when the key is unique. For a payload without `Ord`, use a queue entry with comparison and equality based on the same key.
- Define what updates and resubmissions mean for sequence numbers. Keep each live sequence distinct and handle counter exhaustion if the queue can outlive its range.

## 3. Verify the pop sequence

1. Insert work in a known order with at least two priority groups and ties in each. Include a higher-priority entry enqueued later.
2. Assert the ordered job trace. Add a variant that reverses only priority to expose the wrong direction on arrival.
3. Check empty input and distinct priorities to guard existing behavior.
4. Exercise the same check through the real queue's enqueue and dispatch paths when applying the change.

## Example

[Dispatch equal priorities in arrival order](references/dispatch-equal-priorities-in-arrival-order.md) reproduces two failures. Comparing labels orders ties by name. Reversing only the priority makes newer tied jobs come out first. Reversing the full min-priority key restores the expected dispatch sequence.

## Limitations

- The fixture drains a fixed batch on one thread. Concurrent enqueue order, reprioritization, and sequence rollover need separate tests.
- FIFO within a priority does not establish fairness across priorities when higher-priority work keeps arriving.
- The order of completion can differ from pop order when jobs run in parallel.

## Safety and Side Effects

The sample uses an in-memory heap of synthetic job labels. Changing a live dispatch policy can affect which work starts first. Test the actual queue and consumer against their existing scheduling contract.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md) covers general Rust engineering workflows.
- [Rust BinaryHeap](https://doc.rust-lang.org/std/collections/struct.BinaryHeap.html) documents heap order and iteration.
- [Rust Reverse](https://doc.rust-lang.org/std/cmp/struct.Reverse.html) documents reversing comparisons.

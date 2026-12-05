---
name: rust-iterator-take-while-boundary
description: Preserve the first nonmatching Rust iterator item when parsing a prefix and resuming the same stream. Verify the boundary with Peekable::next_if.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-02"
tags: [rust, iterators, parsing, peekable, testing]
---

# Rust iterator prefix boundaries

## When to Use

- A parser uses `by_ref().take_while(...)` and loses the first record after a header or prefix.
- Code consumes a leading group and then passes the same iterator to another stage.
- The first predicate failure belongs to the next stage and must stay available.

## Prerequisites

- Identify the iterator shared across stages and the predicate that ends the prefix.
- Define which stage owns the item that ends the prefix.
- Prepare cases with a prefix followed by data, data at the start, an all-prefix input, and an empty input.

## Workflow

1. **Capture the boundary failure.** Start with at least one matching item and two later items. Verify the collected prefix and the complete remaining sequence independently.
2. **Check which operation takes the item.** `take_while` reads the first nonmatching item to evaluate its predicate and leaves that item out of the result. `by_ref` keeps the source iterator available for later calls, with that item already consumed.
3. **Use one shared `Peekable` adapter.** For a prefix whose boundary belongs to the next stage, consume matching entries through `next_if`. A failed predicate leaves the inspected item available through that adapter. Keep passing the same `Peekable` between stages.
4. **Make delimiter handling explicit.** If the format uses a separator that should be skipped, inspect and consume it deliberately. If the item is already data, leave it for the next stage.
5. **Verify both phases.** Test an empty prefix, an empty body, and a later record that also matches the prefix predicate. Confirm the prefix ends at its first boundary and all subsequent records reach the consumer in order.

## Example

Run [Keep the first data record](references/keep-the-first-data-record.md). The legacy scan drops the first job record. The corrected scan retains it, with checks for input with no prefix, all-prefix input, and empty input.

## Limitations

- The fixture uses a line iterator with a simple prefix rule. A format with quoted records or embedded newlines needs its own record iterator.
- The example collects the resulting body for exact assertions. A streaming caller can continue consuming the same adapter one item at a time.
- Fallible iterators need tests for errors at the boundary and during both stages.

## Safety and Side Effects

- Run the example in a scratch directory. Compiling it writes a local test program.
- Verify the consumer's treatment of the boundary before changing delimiter parsing or record counts.
- Use synthetic prefixes and records when collecting regression output.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [Iterator::take_while](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.take_while)
- [Peekable::next_if](https://doc.rust-lang.org/std/iter/struct.Peekable.html#method.next_if)

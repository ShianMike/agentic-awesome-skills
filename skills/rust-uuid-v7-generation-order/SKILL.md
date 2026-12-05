---
name: rust-uuid-v7-generation-order
description: Verify creation ordering for Rust UUIDv7 streams. Exercise same-millisecond IDs and backward clock samples with one generator context.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-03"
author: ShianMike
tags: [rust, uuid, uuidv7, ordering, timestamps]
---

# Rust UUIDv7 generation order

## When to Use

- A Rust event list sorted by UUIDv7 reverses entries created in the same millisecond.
- A custom UUIDv7 generator accepts injected timestamps, and backward clock samples can reorder IDs.
- A service must define what its time-ordered IDs guarantee within one producer and across producers.

## Prerequisites

- Locate the UUIDv7 creation function, version of the `uuid` crate, and output comparator used by the actual caller.
- Identify the order the caller expects, such as assignment order in one process or commit order across several writers.
- Use fixed timestamps and a known entropy order in the negative fixture. The example uses the `v7` feature of uuid 1.29.3.

## 1. Trace the timestamp and tie-break bits

1. Inspect how the millisecond timestamp and remaining fields are produced. UUIDv7 places the Unix millisecond value in its leading bits. Independent entropy can put later IDs first when those bits tie.
2. Check whether the generator uses `Uuid::now_v7()`, a hand-built UUID, or `Uuid::new_v7()` with a timestamp context. Look for a context constructed inside every call.
3. Inspect the real sort and record order. A byte sort over standard UUID bytes can differ from database-specific representations or string collations.
4. Include an earlier clock sample after an existing ID when the application promises generator ordering despite clock adjustment.

## 2. Preserve the context for one ordering stream

- For normal system-time generation, use the crate's process-scoped `Uuid::now_v7()` where its documented guarantee matches the application.
- For supplied timestamps, retain one `uuid::timestamp::context::ContextV7` across the ordered stream and pass it to `Timestamp::from_unix` before calling `Uuid::new_v7`.
- Keep access to a custom `ContextV7` on its owning thread or synchronize access. Test how the application's assignment point relates to the order users can observe.
- Use an explicit sequence when the required order crosses processes, restarts, or transaction boundaries. UUID generation order and final publication or commit order can diverge.
- Treat the encoded timestamp as generator data. Keep a separate event-time field where the application must record the original clock sample.

## 3. Test ties, backward samples, and a later tick

1. Supply two equal millisecond samples, then a lower sample and a later one.
2. Prove one valid pair of independently built UUIDv7 values sorts backwards by feeding deterministic byte patterns. Assert their timestamp prefixes are equal.
3. Check the corrected creation sequence with strict comparisons and observe the encoded millisecond prefixes. A passing uniqueness check alone cannot detect a reversal.
4. Run the same assertions through the actual ordering boundary, such as the persistence query, event reader, or merge stage, when that behavior is in scope.

## Example

[Order IDs across clock samples](references/order-ids-across-clock-samples.md) shows independent UUIDs reversing when their timestamps tie. A retained context preserves generation order through a repeated millisecond and a backward clock sample.

## Limitations

- The fixture uses one crate version and one sequential generator. Counter rollover, multiple threads, other processes, persistence, and distributed clocks need their own tests.
- The test compares the native `Uuid` ordering. Verify the storage engine's comparator for any database or encoded representation.
- Source event timestamps can differ from the timestamp encoded by the generator when the clock moves backward.

## Safety and Side Effects

The sample creates synthetic UUIDs in memory. Check existing primary keys, sort contracts, and persisted consumers before altering a real ID generator. Keep fixed entropy confined to the negative test.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md) covers general Rust engineering.
- [Postgres Best Practices](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/postgres-best-practices/SKILL.md) covers the database primary-key decision.
- [RFC 9562 section 5.7](https://www.rfc-editor.org/rfc/rfc9562.html#section-5.7) describes the UUIDv7 layout.
- [uuid ContextV7](https://docs.rs/uuid/latest/uuid/timestamp/context/struct.ContextV7.html) and [uuid now_v7](https://docs.rs/uuid/latest/uuid/struct.Uuid.html#method.now_v7) describe generator ordering and context behavior.

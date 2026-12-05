---
name: rust-json-buffer-reuse
description: Repair stale JSON bytes in reused Rust buffers. Verify overwrite length and stage replacements so a serialization error preserves the previous payload.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-02"
tags: [rust, serde-json, io, buffers, testing]
---

# Rust JSON buffer reuse

## When to Use

- A shorter JSON value written into a reused buffer fails to parse because old bytes remain.
- Code replaces a record with `Cursor<Vec<u8>>` and forwards the entire vector.
- A failed serialization must leave the last valid payload available.

## Prerequisites

- Identify the buffer owner, write entry point, and exact slice passed to consumers.
- Determine whether the operation appends, patches a range, or replaces the whole payload.
- Define what the caller expects to read after a serialization error.

## Workflow

1. **Reproduce a shorter replacement.** Seed the buffer with valid JSON, write a smaller record using the application's writer, and inspect the published length and bytes. Parse the entire slice that consumers receive.
2. **Separate position from length.** A new `Cursor<Vec<u8>>` begins at position zero. An overwrite can advance the cursor while leaving the vector's old suffix intact. Track the new record's end and the storage's length independently.
3. **Choose the replacement operation.** Clear a disposable `Vec<u8>` before serializing directly into it. For an in-place full cursor rewrite, start at zero and truncate the vector to the measured position after successful serialization. For a payload that readers still need after an error, serialize into a separate scratch buffer and swap only after success.
4. **Verify failure behavior.** Use a payload that writes a prefix before returning a serialization error. Assert that callers still read the previous valid bytes when the operation promises to preserve them. Then retry a successful write and verify the exact contents.
5. **Exercise the consumer.** Run a shorter replacement followed by a longer one through the real framing, cache, or transport path. Verify the downstream parser sees the intended complete record.

## Example

Run [Replace JSON in a reused buffer](references/replace-json-in-a-reused-buffer.md). It verifies that an overwrite leaves a trailing suffix, truncation fixes the recorded length, and staging preserves the previous payload across a partial serialization error.

## Limitations

- The fixture uses in-memory byte vectors. File replacement, network framing, and concurrent readers have their own publication and persistence requirements.
- Truncation after a successful write resolves the extra length. An in-place write can still partially modify the original if serialization fails.
- Staging can retain allocations for two payload buffers. Check its memory use with representative records.

## Safety and Side Effects

- Run the example in a scratch Cargo project. It creates local build artifacts and uses synthetic arrays.
- Preserve the existing append or range-update contract when the buffer can contain more than one record.
- Swap staged bytes into the published buffer while holding whatever ownership or synchronization the application uses for readers.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Robius state management](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/robius-state-management/SKILL.md) for application state persistence.
- [Cursor::new](https://doc.rust-lang.org/std/io/struct.Cursor.html#method.new)
- [serde_json::to_writer](https://docs.rs/serde_json/1.0.154/serde_json/fn.to_writer.html)

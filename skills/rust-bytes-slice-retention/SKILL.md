---
name: rust-bytes-slice-retention
description: Diagnose a Rust Bytes slice retaining a much larger frame. Verify owner lifetime and copy small long-lived fields at the persistence boundary.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, bytes, memory, allocation, testing]
---

# Rust Bytes slice retention

## When to Use

- A cache or queue holds tiny `Bytes` slices derived from large input frames.
- Dropping a parent frame leaves its memory owned by a surviving slice.
- A parser needs to preserve short-lived zero-copy views while storing compact long-lived values.

## Prerequisites

- Trace the parent buffer, its views, and the owners that can outlive parsing.
- Identify the handoff to a cache, queue, or application state.
- Establish representative parent and retained field sizes, along with how long each field lives.

## Workflow

1. **Reproduce ownership retention.** Give the frame a detectable drop through `Bytes::from_owner` in a test. Retain a nonempty `slice`, drop the original handle, and verify the owner still lives while the slice's bytes remain readable.
2. **Locate the ownership boundary.** Check which views actually outlive the frame. Their visible `len` describes the view. The backing allocation can be much larger, and it stays live as long as a sharing handle needs it.
3. **Copy selected long-lived data.** When the retained field is small relative to its frame, use `Bytes::copy_from_slice` on the view before storing it. Keep ordinary shared slices for consumers whose lifetime is close to the frame or whose payload size makes copying costly.
4. **Verify independent ownership.** Drop the original frame and each shared view. Assert the owner is released while the copied bytes remain readable. Exercise cache hits and evictions through the normal API when the value is persisted.
5. **Measure the application trade-off.** Use a representative workload to measure live heap, allocation rate, and latency after the change. Check the ratio of retained field size to buffer size and the expected lifetime.

## Example

The [frame owner lifetime fixture](references/test-frame-owner-lifetime.md) compares an eight-byte view held from a 256 KiB frame with an independent copy. A drop counter verifies when the associated owner is released.

## Limitations

- The fixture observes owner drops. Process RSS can remain high when an allocator retains freed memory for reuse.
- Copying allocates and copies the field. Size and lifetime distribution determine whether a particular cache benefits.
- The example tests one owner per frame. Production buffers can have other views or aliases that extend their lifetime.

## Safety and Side Effects

- Run the fixture in a scratch Cargo project. It allocates synthetic in-memory frames and writes local build artifacts.
- Preserve the byte range and exact field value when changing ownership. Exercise the same downstream parser or cache interface.
- Check both retained memory and hot-path copying before applying the change broadly.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Rust async patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-async-patterns/SKILL.md)
- [Bytes::slice](https://docs.rs/bytes/latest/bytes/struct.Bytes.html#method.slice)
- [Bytes::from_owner](https://docs.rs/bytes/latest/bytes/struct.Bytes.html#method.from_owner)
- [Bytes::copy_from_slice](https://docs.rs/bytes/latest/bytes/struct.Bytes.html#method.copy_from_slice)

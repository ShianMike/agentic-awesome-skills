---
name: rust-wasm-memory-views
description: "Use when Rust WebAssembly calls grow linear memory and cached JavaScript typed arrays become empty, stale, or unsafe to keep across calls."
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, webassembly, wasm, javascript, linear-memory, typed-arrays]
---

# Rust WebAssembly Memory Views

## When to Use

- JavaScript reads an empty typed array or gets undefined bytes after a Rust Wasm export runs.
- A host bridge holds a view across an export that can allocate or grow linear memory.
- Typed array slices cross an async boundary and need an explicit ownership contract.

## Prerequisites

- Record the Rust target, host runtime and version, and the instance that owns the exported `WebAssembly.Memory`.
- Identify whether the bridge uses an unshared fixed-length buffer, shared memory, or a resizable buffer API. The fixture uses the default unshared fixed-length buffer.
- Document which exports can grow memory and how long each guest pointer and length remain valid.

## 1. Reproduce growth across the host boundary

1. Capture the instance's `memory.buffer` and the original view's byte length before a call that can grow it.
2. Check the growth result using the actual ABI. A Rust `memory_grow` failure returns `usize::MAX`. In a wasm32 export returning `u32`, normalize the JavaScript i32 result with `>>> 0` before comparing with `0xffff_ffff`.
3. After successful growth, compare the old view with a view created from current `memory.buffer`. The old unshared fixed-length buffer can be detached even while guest bytes remain present.

## 2. Reacquire a view and respect pointer lifetime

1. Read `memory.buffer` after the last guest call that could have grown it. Then construct the view and validate the offset and length against that buffer.
2. Check the guest's ownership and lifetime separately. A refreshed buffer does not make a freed, moved, or reused guest allocation valid. Obtain a new pointer when the ABI requires it.
3. Use `subarray` for an immediate borrowed view. Use `Uint8Array.prototype.slice` to keep an owned copy beyond the next guest call or async handoff. Apply the current buffer and bounds checks before making that copy.

```javascript
const buffer = memory.buffer;
if (!Number.isSafeInteger(offset) || !Number.isSafeInteger(length) ||
    offset < 0 || length < 0 || offset > buffer.byteLength ||
    length > buffer.byteLength - offset) {
  throw new RangeError("guest byte range is out of bounds");
}
const view = new Uint8Array(buffer, offset, length);
```

## 3. Verify the bridge in the shipping runtime

1. Force a successful guest-side grow in a synthetic module. Assert that the original view becomes stale and a refreshed view still reads known bytes.
2. Check a copy retained before growth. Test invalid bounds and the guest's allocation lifetime separately when they are part of the integration.
3. Repeat against the bundled host bridge when generated glue or worker boundaries can change memory or view ownership.

## Example

Run the [Rust and Node.js memory-growth fixture](references/detached-view-after-memory-growth.md). It reserves a test page, marks bytes in that page, then grows memory again.

## Limitations

- The fixture tests one memory in Node.js. Browser workers, wasm-bindgen glue, shared memory, resizable buffers, and pointer invalidation need separate checks.
- Buffer detachment is separate from guest allocation lifetime. The fixture uses a page reserved solely for the test.

## Safety and Side Effects

- The example builds a local Wasm artifact and writes synthetic bytes only inside one test instance.
- Run the fixture with the module built from the included Rust source. Production bridges should validate guest ranges and avoid retaining private data beyond its required lifetime.

## Related Skills and Documentation

- For Rust target choices in Makepad, see [Makepad Platform](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/makepad-platform/SKILL.md).
- For general Rust project setup, see [Systems Programming Rust Project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md).
- See [WebAssembly JavaScript interface](https://webassembly.github.io/spec/js-api/), [Rust memory_grow](https://doc.rust-lang.org/core/arch/wasm32/fn.memory_grow.html), and [Rust target support](https://doc.rust-lang.org/rustc/platform-support/wasm32-unknown-unknown.html).

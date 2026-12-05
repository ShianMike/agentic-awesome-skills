---
name: node-worker-buffer-transfer
description: Transfer a bounded byte payload to a Node.js worker while preserving live Buffer views. Diagnose detached or pooled backing stores and verify worker-side bytes.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [nodejs, worker-threads, buffers, structured-clone, concurrency]
---

# Node.js worker buffer ownership

When a worker needs bytes, first establish which part of memory it owns and which code still reads it. A transfer list moves an entire backing `ArrayBuffer`. Other views backed by that buffer become detached even when they describe different ranges.

## When to Use

- A read from the sender becomes empty after `worker.postMessage()`.
- A buffer created by Node.js throws `DataCloneError` when listed for transfer.
- A sliced packet must cross a worker boundary without sending its surrounding allocation or invalidating a parser's remaining bytes.

## Prerequisites

Find the producer, message consumer, supported Node.js versions, and the exact call that supplies a transfer list. Inspect `byteOffset`, `byteLength`, and `buffer.byteLength` with synthetic metadata. A view covering the full buffer gives no proof of exclusive ownership.

## 1. Trace the ownership boundary

- Follow slices, `subarray()` calls, retained `DataView` instances, buffers in caches, and callbacks that run after dispatch. Test ownership at the backing store.
- Inspect the allocator. Node marks its internal buffer pool as untransferable. Even a short `Buffer` can describe a region of a larger allocation. Treat unknown ownership and pooling as reasons to normalize the payload.
- Verify the receiver's expected type separately. A `Buffer` cloned or transferred by the worker message mechanism arrives as a `Uint8Array`. Construct a receiver-side view with the received offset and length if the consumer requires `Buffer` methods.

## 2. Choose how the bytes move

- Transfer the existing buffer when the sender deliberately relinquishes its exclusive backing allocation and the entire allocation belongs in the message.
- If existing views must survive, copy the exact byte range into an independent `Uint8Array` and transfer the new `.buffer`. Copy a view as a view, for example `Uint8Array.from(payload)`. For non-byte typed arrays, first construct a `Uint8Array` over their exact byte offset and byte length if the wire contract is raw bytes.
- Use an ordinary message without a transfer list when structured cloning is acceptable. Size the backing storage deliberately before cloning a pooled or sliced input.
- Define who owns bytes after success, and what data the sender can retry after a worker error. Measure latency and memory on representative packet sizes before optimizing away a copy.

## 3. Verify both sides

- Assert that the worker receives the exact bytes and the receiver uses the correct view. Include nonzero offsets, sibling views, and empty payloads relevant to the real interface.
- Assert whether sender views remain readable or detach, depending on the documented ownership contract. Exercise a pooled buffer if the producer can use one.
- Check worker error, deadline, and teardown behavior separately in the application's dispatch path.

## Example

Run the [worker transfer fixture](references/transfer-only-the-packet.md) to reproduce sibling-view detachment and prove that a bounded copy keeps the sender's views intact.

## Limitations

- The fixture covers Node.js `worker_threads`, byte arrays, and a single worker. It does not benchmark copy costs or cover shared memory, browser workers, native add-ons, or arbitrary object graphs.
- Runtime behavior can depend on the Node.js version and allocator. Verify the actual production allocation path.

## Safety and Side Effects

Run the fixture with synthetic bytes. A transfer invalidates aliases to the moved backing store. Keep private payloads and bytes outside the authorized range out of messages and logs. The fixture starts and terminates its own local worker.

## Related Skills and Documentation

- [Node.js worker threads](https://nodejs.org/download/release/v24.12.0/docs/api/worker_threads.html#considerations-when-transferring-typedarrays-and-buffers)
- [Node.js Buffer allocation](https://nodejs.org/download/release/v24.12.0/docs/api/buffer.html#static-method-bufferallocunsafesize)
- [Node.js Backend Patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/nodejs-backend-patterns/SKILL.md)

---
name: node-writable-backpressure
description: Fix Node.js Writable producers that keep writing after write returns false. Preserve the accepted chunk, bound queued bytes, and verify ordered delivery.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [nodejs, streams, backpressure, writable, performance]
---

# Node.js Writable backpressure

A call to `Writable.write()` can accept a chunk and return `false`. That return asks the producer to pause before supplying another chunk. Retrying the accepted chunk can duplicate data. Ignoring the signal can let the queue grow while the destination is slow.

## When to Use

- A fast producer buffers an entire export behind a slow file, socket, or custom sink.
- A retry loop duplicates bytes after `write()` returns `false`.
- A hand-written stream loop needs to preserve order, propagate errors, and complete cleanly.

## Prerequisites

Identify the producer, sink, Node.js version, stream mode, and lifecycle owner. Trace which component calls `end()`, how failures reach the caller, and whether multiple producers write to the same stream. Inspect `writableHighWaterMark` and `writableLength` in the correct units.

## 1. Choose who manages the flow

- Use `pipeline()` when the source and destination can be composed as streams or supported iterables. Verify that its destruction and end behavior suit the application.
- When writing manually, send each chunk once. If `write()` returns `false`, pause the producer until `drain` or until a failure, close, or cancellation ends the operation. Resume from the next chunk.
- If several producers share a writable, coordinate them through a single flow-control owner. Independent loops can keep writing while another caller is waiting.

## 2. Handle the lifetime as well as the buffer

- Register error and premature-close handling before producing data. Propagate errors from the sink and honor the caller's cancellation or timeout while waiting for progress.
- Verify the owner calls `end()` when appropriate and awaits completion, for example with `finished()` when both sides of a stream have the expected lifecycle.
- Treat `highWaterMark` as a threshold. A single larger chunk can already exceed it. Object mode counts queued objects, so control both item count and item size when memory matters.

## 3. Verify with a slow synthetic sink

- Make writes complete asynchronously so the queue builds under the original code. Record the peak queued length and compare exact chunk order, count, and content.
- Verify the backpressured producer pauses and resumes without duplication. Exercise final flushing, a sink error, and cancellation separately when those paths are relevant.
- Report observed queue measurements with the tested sink, chunk sizes, and node version. Use representative workloads for latency and memory claims.

## Example

Run the [slow writable fixture](references/respect-drain-without-replaying-a-chunk.md) to compare a 12-byte queue with an explicitly backpressured three-byte queue and identical ordered output.

## Limitations

- The fixture uses one producer and an in-memory byte sink. It does not test socket errors, object mode, file durability, higher concurrency, or production memory use.
- Other writers, intermediary queues, and oversized chunks affect total buffering independently of this sink's threshold.

## Safety and Side Effects

Use synthetic chunks to reproduce queue behavior. Keep the fixture small and local. The example creates no network connections and writes no files.

## Related Skills and Documentation

- [Node.js Writable.write](https://nodejs.org/download/release/v24.12.0/docs/api/stream.html#writablewritechunk-encoding-callback)
- [Node.js backpressuring in streams](https://nodejs.org/en/learn/modules/backpressuring-in-streams)
- [Node.js Backend Patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/nodejs-backend-patterns/SKILL.md)

---
name: yjs-shared-state-mutations
description: Fix Yjs edits that appear locally but never reach peers. Replace plain values or use nested shared types and verify the emitted update.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [yjs, javascript, crdt, collaboration, local-first]
---

# Yjs shared state mutations

Use a shared-type operation for every replicated edit. A plain object stored in a `Y.Map` can change by reference in the originating process without a Yjs transaction recording the edit.

## When to Use

- An edit is visible in a local view or `toJSON()` while connected peers stay stale.
- A nested JavaScript value came from `Y.Map.get()` and the code assigns properties on it directly.
- A provider appears to miss some edits and you need to verify whether Yjs emitted them.

## Prerequisites

- The Yjs version, document type and write path you are investigating.
- An expectation for the granularity of concurrent edits. Identify which fields peers may edit independently.
- Two fresh in-memory `Y.Doc` instances for the first regression test. The example uses Node.js and Yjs 13.

## 1. Trace the write and update

1. Read the value at the mutation site. Identify plain JSON values and actual Yjs shared types, including nested values.
2. Sync a synthetic initial state into a second document using the normal update APIs. Subscribe to the source document's `update` event after initialization.
3. Apply only the updates from the edit to the second document. Compare its state to the first document and check the emitted update count.

## 2. Use the intended shared operation

- For an atomic record, create a fresh value and call `map.set(key, replacement)`. Copy any nested structures you change and avoid mutating values previously inserted into Yjs.
- For fields that should merge independently, use an appropriate nested shared type, such as a `Y.Map` whose fields change through `set` or `delete`.
- When several related mutations must notify together, group the shared operations in `doc.transact()`. Directly assigning a property of plain JSON inside a transaction still produces no Yjs operation for that assignment.
- When changing the stored schema, plan how existing records and mixed client versions will be read before deploying writers that assume the new representation.

## 3. Verify replication

- Assert the originating value, at least one emitted update and the receiving value after replay. Check unchanged fields as well.
- If using nested shared types for independent edits, also test concurrent edits on both peers before synchronizing.
- Once local update replay passes, test the provider, persistence and reconnect behavior if those are part of the issue.

## Example

[Observe a missed Yjs update](references/compare-two-yjs-documents.md) shows a local change with no outgoing update, then verifies both whole-value replacement and a nested shared-type write.

## Limitations

- The example uses direct in-memory update replay. It does not exercise a provider, conflict ordering, persistence, reconnects or document migrations.
- Whole-value replacement is appropriate for an atomic value. Concurrent replacement of a record can supersede other fields even when each author changed a different field.

## Safety and Side Effects

The example uses two synthetic documents and installs a pinned package only in a disposable project. Applying the workflow to a live document can propagate changes to other peers. Use a local copy for diagnosis and a compatible rollout for any representation change.

## Related Skills and Documentation

- [Frontend developer](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/frontend-developer/SKILL.md) for application state and UI boundaries.
- [Yjs shared types](https://docs.yjs.dev/getting-started/working-with-shared-types) for JSON aliasing and transactions.
- [Yjs document updates](https://docs.yjs.dev/api/document-updates) for update subscriptions, state snapshots and replay.

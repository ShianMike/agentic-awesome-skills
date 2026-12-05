---
name: rust-sqlx-sqlite-conflict-rowids
description: Verify Rust SQLx insert results after SQLite uniqueness conflicts. Use an optional RETURNING row to distinguish a skipped insert from a new ID.
category: database
risk: critical
source: self
source_type: self
date_added: "2026-12-03"
author: ShianMike
tags: [rust, sqlx, sqlite, upsert, returning, rowid]
---

# Rust SQLx SQLite conflict row IDs

## When to Use

- A Rust SQLx insert with `ON CONFLICT DO NOTHING` reports an ID for a row it skipped.
- A duplicate request is classified as newly created or is associated with an unrelated record.
- A SQLite repository must distinguish creation, a uniqueness conflict, and a database error.

## Prerequisites

- Locate the exact INSERT, conflict target, SQLx result call, and caller interpreting the ID.
- Confirm the SQLite version used through the actual connection. `RETURNING` requires SQLite 3.35.0 or newer.
- Identify what the caller promises after conflict. The example reports a skipped insert separately from a newly created ID.

## 1. Reproduce the stale connection value

1. Use one disposable connection. Insert two rows with different unique keys and IDs, then try to insert the first key again.
2. Record the statement's affected-row count and `last_insert_rowid()`. A skipped insert can affect zero rows and leave the connection's last successful row ID in place.
3. Assert which row owns that ID. Choose a fixture where the last successful insert and the conflicted row are different, so the bug cannot appear to return the existing row correctly.
4. Trace whether downstream code treats an ID as proof of creation, fetches another record, or emits a creation event.

## 2. Return the result of this statement

- Keep the intended unique constraint and use a conflict target such as `ON CONFLICT(slug) DO NOTHING`. Append `RETURNING id` to a single-row insert.
- In SQLx, decode the ID with `query_scalar::<Sqlite, i64>` and `fetch_optional`. One returned row supplies the new ID. An absent row represents the targeted conflict. Propagate other SQL errors through the caller's existing error path.
- If the caller must also retrieve an existing row, query it by the same unique key and choose a transaction or retry policy that matches the application's concurrent delete and update behavior.
- On older SQLite, interpret `rows_affected()` for the actual insert before using connection-local row ID state. Check your statement and driver on that version.
- Use a multi-row result API for bulk inserts. `fetch_optional` only returns the first row if more than one is produced.

## 3. Verify the caller and commit boundary

1. Test a new row, a duplicate whose stored row differs from the latest successful insert, and another new row after the conflict.
2. Assert the returned IDs and the stored rows together. Include the existing payload so a hidden update cannot pass.
3. Keep the creation outcome provisional until the containing transaction commits. Exercise rollback or commit errors separately if the caller publishes an event or response based on the ID.
4. Check separate failure handling for other constraints. Record the SQLite runtime, SQLx version, and conflict target tested.

## Example

[Return only the inserted ID](references/return-only-the-inserted-id.md) shows a duplicate returning another row's ID when the caller trusts the connection state. A statement-level `RETURNING` produces no ID for the duplicate and returns the newly inserted ID on success.

## Limitations

- The fixture covers one in-memory rowid table, one connection, and a single-row `DO NOTHING` operation.
- `DO UPDATE` can return an updated row. A returned ID alone cannot distinguish the insert and update paths in that case.
- Concurrent writes, pools, commit failures, triggers, and other database engines require separate checks.

## Safety and Side Effects

The example creates and mutates a synthetic in-memory SQLite table. Use a disposable database for regressions. A production change can alter response status and event creation, so exercise the existing caller before changing its result contract.

## Related Skills and Documentation

- [SQLx SQLite Transactions](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/sqlx-sqlite-transactions/SKILL.md) covers commit boundaries and connection ownership.
- [SQLite Development](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/sqlite-development/SKILL.md) covers general SQLite workflows.
- [SQLite last insert row ID](https://www.sqlite.org/c3ref/last_insert_rowid.html), [SQLite RETURNING](https://www.sqlite.org/lang_returning.html), and [SQLx optional scalar fetch](https://docs.rs/sqlx/latest/sqlx/query/struct.QueryScalar.html#method.fetch_optional) describe the APIs.

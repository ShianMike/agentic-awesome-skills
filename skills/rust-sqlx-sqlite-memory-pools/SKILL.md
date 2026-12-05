---
name: rust-sqlx-sqlite-memory-pools
description: Verify SQLite in-memory schema visibility across distinct SQLx pool connections. Reproduce private databases and test the shared fixture's lifetime.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, sqlx, sqlite, pooling, testing]
---

# Rust SQLx SQLite in-memory pools

## When to Use

- A SQLite test creates a table successfully and a later operation on the pool reports it missing.
- A test passes on one connection and loses data when two connections are leased simultaneously.
- A SQLx fixture needs to know when an in-memory database is created, shared, and discarded.

## Prerequisites

- Identify the SQLx version, SQLite build, connection options, and pool limits.
- Locate the connection that seeds the schema and the connection that consumes it.
- Use a test that can hold two independent leases while checking each one's schema.

## Workflow

1. **Reproduce on two simultaneous leases.** Create a table and commit a row using one acquired connection. Keep that lease while acquiring another and query `sqlite_schema` and the stored row from the second. Queries made through consecutive pool calls may reuse the same connection.
2. **Check how the options were constructed.** An ordinary SQLite `:memory:` filename creates a private database per connection. For SQLx 0.9.1, parsing `sqlite::memory:` creates named in-memory options with sharing enabled. The low-level `filename(":memory:")` builder follows a different path. Inspect the version actually in use.
3. **Match the fixture to the tested behavior.** Use a single long-lived connection for a private memory fixture. For a multi-connection in-memory fixture, verify that all connections use the same database identity and sharing settings. For behavior that depends on production file locking or persistence, use an isolated file-backed fixture.
4. **Verify isolation and lifetime.** Check that the same shared options let the second live lease read the exact committed row. Separately opened options can create independent fixtures. Verify that the in-memory schema disappears after closing the last associated connection.
5. **Keep the database alive for the test.** When checking pool recycling, account for idle timeouts, maximum connection lifetime, and errors that discard connections. Retain a live connection for the entire period during which the fixture needs the in-memory data, or use a file-backed test.

## Example

Run [Check two live connections](references/check-two-live-connections.md). The first pool has an initialized connection and a second private connection without the table. The second pool shares the schema and row between simultaneous leases. Closing it removes the in-memory contents.

## Limitations

- The named shared fixture is verified with SQLx 0.9.1 and its bundled SQLite. Check support before using shared cache with another SQLite build.
- Shared cache changes SQLite locking behavior. File-backed WAL or production contention require their own tests.
- The fixture verifies schema visibility after completed statements. Transaction isolation needs a separate case.

## Safety and Side Effects

- Run the example in a scratch Cargo project. It creates only synthetic in-memory data and local build artifacts.
- Use distinct test database identities when tests run in parallel.
- Treat losing the final connection as losing an in-memory database. Pick storage that fits the application's persistence requirement.

## Related Skills and Documentation

- [SQLite development](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/sqlite-development/SKILL.md)
- [SQLx SQLite transactions](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/sqlx-sqlite-transactions/SKILL.md)
- [SQLite in-memory databases](https://www.sqlite.org/inmemorydb.html)
- [SQLite shared-cache trade-offs](https://www.sqlite.org/sharedcache.html)
- [SQLx SQLite connection options](https://docs.rs/sqlx/latest/sqlx/sqlite/struct.SqliteConnectOptions.html)

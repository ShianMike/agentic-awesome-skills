---
name: idempotent-write-replay
description: Make a committed application write safe to retry after a lost response. Verify replay, changed payload conflicts and rollback in a local database.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [idempotency, retries, sqlite, data-integrity, transactions]
---

# Idempotent write replay

Record the business write and its replay result together. When a caller receives an ambiguous failure after a commit, the same operation key should recover the original outcome without creating a second record.

## When to Use

- Retrying a create action after a timeout creates a duplicate record.
- A job launcher or message handler needs a stable response for repeated delivery.
- A server needs to recognize accidental reuse of an operation key with different inputs.

## Prerequisites

- The authenticated caller scope, operation name, mutable fields and intended replay semantics.
- A stable client operation key that survives retries, plus a documented retention window.
- A transaction boundary that can store both the business write and its replay record.

## 1. Define what constitutes the same intent

1. Scope the key to the authenticated caller and operation. Include the fields that materially affect the write in a validated, canonical comparison.
2. Define the outcome for a repeated key and equivalent input. Preserve the original resource ID or another stable success result.
3. Define a conflict response for the same scoped key with different inputs. Establish retention and decide what callers should do after the protected window.

## 2. Store the replay record atomically

- Enforce uniqueness with a database constraint and use the database's concurrency behavior to make key claim and mutation indivisible. Guard against two workers both acting after a failed pre-check.
- Commit the business write and its replay data in the same transaction. Return success after commit.
- Replay the recorded result when a matching key already exists. Reject incompatible inputs before applying another mutation.
- For side effects outside the transaction, use an outbox and downstream deduplication or reconciliation appropriate to the service. A local transaction covers only its own committed effects.

## 3. Verify at the failure boundaries

- Discard a successful response after commit and retry through another connection. Assert one business record and identical result IDs.
- Reuse the key with different inputs and verify a conflict without side effects. Test a separate caller using the same key when caller scope matters.
- Fail before commit and check for rollback of both business and replay state. Run a concurrent test when more than one worker can handle the operation.

## Example

[Replay an export request after a lost response](references/verify-write-replay-after-commit.md) compares duplicate creation with an atomic write and replay record in a local SQLite database.

## Limitations

- The fixture uses sequential SQLite transactions with distinct connections. It does not exercise distributed workers, concurrent contention, key expiry, HTTP status mapping, or external side effects.
- Canonicalization depends on the request schema. Validate inputs consistently before storing or comparing a request identity.

## Safety and Side Effects

The example creates a disposable database and synthetic export requests. The real write path should use existing authorization and retention rules and protect stored inputs and response data.

## Related Skills and Documentation

- [Backend architect](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/backend-architect/SKILL.md) for broader service design and transactional outbox guidance.
- [Safe retries with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) for client request identity and semantically equivalent responses.
- [SQLite transactions](https://www.sqlite.org/lang_transaction.html) for writer contention and transaction modes.

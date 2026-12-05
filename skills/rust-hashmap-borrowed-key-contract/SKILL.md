---
name: rust-hashmap-borrowed-key-contract
description: Fix Rust HashMap misses caused by a Borrow key whose equality or hash differs from the owned key. Verify canonical lookup and update behavior.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-02"
tags: [rust, hashmap, borrow, equality, testing]
---

# Rust HashMap borrowed key contract

## When to Use

- An owned key finds a Rust `HashMap` entry and an equivalent borrowed query misses.
- A key wrapper implements `Borrow<str>` and also normalizes or adds information in `Eq` or `Hash`.
- A map changes its key format and needs a verified policy for equivalent keys, updates, and misses.

## Prerequisites

- Identify the declared key type and the query type at the failing call to `get`, `contains_key`, or `remove`.
- Find the owned `Eq` and `Hash` implementations and the exact data returned by `Borrow::borrow`.
- Confirm the application's equivalence policy and collect representative keys for inserts, updates, and lookups.

## Workflow

1. **Reproduce the lookup mismatch.** Insert through the normal write entry point. Query it through the owned key and the borrowed form. Check the result against the lookup contract using keys that differ along one policy boundary.
2. **Compare owned and borrowed semantics.** `HashMap` uses the borrowed query's `Hash` and `Eq` for lookup. Assert that two keys compare the same before and after borrowing. When checking hashes, hash both forms with the same hasher configuration and compare the outcomes.
3. **Make the representation consistent.** For normalized string keys, store canonical strings and apply the same policy at every raw input boundary. Use the standard `String` to `str` borrowed lookup on the canonical value. A custom wrapper can implement `Borrow` when its borrowed representation preserves the owned semantics. Use `AsRef` for a view whose equality differs.
4. **Validate every operation used by callers.** Test equivalent inserts, a different key, a missing key, and each borrowed lookup path. When migrating existing keys, choose a collision policy before reindexing and verify which values survive an update or merge.
5. **Run the consumer's tests.** Check its normal write and read paths, including deserialization or cache population if they create keys. Confirm both hit and miss behavior for representative inputs.

## Example

Run [Check borrowed lookup and normalization](references/check-borrowed-lookup.md). It reproduces a missed job label with an inconsistent `Borrow<str>` implementation and then verifies a normalized index through insert and lookup.

## Limitations

- The fixture defines case insensitivity for ASCII labels. Unicode text needs an explicit normalization and case-matching policy.
- Normalizing a raw string can allocate. Measure the real hot path before choosing a specialized borrowed representation.
- Equal hash outputs can occur for different keys. Check equality directly as well.

## Safety and Side Effects

- Use a scratch directory for the example. Compiling the tests writes one local executable.
- A change in key equivalence can merge previously distinct entries. Resolve conflicts using the application's data policy before rewriting a persisted index.
- Retain original display text separately when consumers need the submitted spelling.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [Borrow trait contract](https://doc.rust-lang.org/std/borrow/trait.Borrow.html)
- [HashMap::get](https://doc.rust-lang.org/std/collections/struct.HashMap.html#method.get)

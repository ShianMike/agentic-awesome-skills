---
name: rust-hashmap-disjoint-updates
description: Update two Rust HashMap entries without leaving a partial mutation. Verify disjoint keys, missing values, and checked arithmetic before assignment.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, hashmap, borrowing, data-integrity, testing]
---

# Rust HashMap disjoint updates

## When to Use

- A two-entry Rust map operation changes its first value before a second lookup or calculation fails.
- A caller replaces sequential mutable lookups with `HashMap::get_disjoint_mut`.
- A transfer must handle two queries that resolve to the same key.

## Prerequisites

- Identify the owned key type, borrowed query type, and their equality policy.
- Define outcomes for equivalent keys, missing entries, and invalid arithmetic.
- Use Rust 1.86 or newer for the standard-library `get_disjoint_mut` shown here.

## Workflow

1. **Reproduce an incomplete change.** Update one entry and force the next check to fail. Assert the operation's error and compare both entries with the original state.
2. **Validate disjoint keys.** Compare the queries under the same equality contract the map uses. Apply the application's same-key outcome before calling `get_disjoint_mut`, which can panic when queries select the same value.
3. **Resolve both entries before modifying either.** Call `get_disjoint_mut` with the two queries and handle `None` for any missing entry.
4. **Stage the new values.** Calculate both updates using checked operations before assigning either. Keep any operation that can fail ahead of assignment while the same caller owns the mutable access.
5. **Verify success and every rejection.** Check that the intended transfer changes both entries. Check same-key, missing entries, insufficient quantity, and overflow. Compare the complete state after each failure.

## Example

Run [Prepare both map updates](references/prepare-both-map-updates.md). A missing destination leaves a decrement under the old code. The corrected code validates both changes and preserves all entries on rejected operations.

## Limitations

- The example updates one in-memory map with exclusive mutable access. A multi-store operation needs a transaction or application-specific consistency policy.
- The duplicate check in `get_disjoint_mut` scales quadratically with the number of queries. The example uses two.
- The fixture uses exact string equality. Custom equality or canonicalization needs cases for equivalent inputs.

## Safety and Side Effects

- Run the example in a scratch directory. It compiles one executable and changes only synthetic map entries.
- Keep the complete read-check-write sequence within the application's existing synchronization boundary.
- Verify observable error ordering if callers depend on it.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [HashMap::get_disjoint_mut](https://doc.rust-lang.org/std/collections/struct.HashMap.html#method.get_disjoint_mut)
- [Rust integer checked addition](https://doc.rust-lang.org/std/primitive.u32.html#method.checked_add)

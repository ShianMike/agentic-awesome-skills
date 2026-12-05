---
name: rust-f64-total-order-sorting
description: Sort Rust floating-point records with an explicit policy for NaN, signed zero, and infinity. Reproduce partial comparison failure and verify the order.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, floating-point, sorting, nan, testing]
---

# Rust floating-point total order

## When to Use

- A Rust sorter unwraps `partial_cmp` and panics on a NaN.
- A consumer needs NaN values at the end or a deterministic order for every floating-point representation.
- Sort behavior around signed zero, infinities, or ties affects the visible output.

## Prerequisites

- Identify how the application interprets NaN, infinities, and both signs of zero.
- Determine whether equal display values should retain their order or use a secondary key.
- Choose a fixture with both signs of NaN and zero, ordinary values, and infinities.

## Workflow

1. **Reproduce an incomparable pair.** Pass NaN through the existing comparator. `partial_cmp` returns `None` for comparisons involving NaN, so unwrapping it can panic during sorting.
2. **Choose the intended total order.** Use `f64::total_cmp` when the IEEE total order fits the requirement. It orders negative NaNs before negative infinity and distinguishes negative zero from positive zero.
3. **Encode display or missing-value rules directly.** If the application treats NaNs as missing, compare that classification first. Compare numeric values within the numeric group and handle zero equivalence according to the contract.
4. **Verify comparator and tie behavior.** Return a consistent ordering when comparing either direction and across groups. Use stable sorting when equal keys should preserve arrival order, or provide an explicit secondary key.
5. **Assert the final consumer sequence.** Compare labels or IDs independently of floating-point equality. Verify both signed zeros remain present and NaNs appear where the selected policy requires.

## Example

Run [Sort readings with an explicit NaN policy](references/sort-readings-with-explicit-nan-policy.md). It verifies IEEE total ordering and a display order that puts missing readings last and preserves the arrival order of signed-zero ties.

## Limitations

- The fixture uses fixed `f64` bit patterns and a small input. Performance on representative inputs needs a separate test.
- Moving NaNs to an end of a report leaves the application responsible for how it computes statistics from them.
- Maps and sets keyed by floating-point wrappers need equality and hashing policies aligned with their chosen ordering.

## Safety and Side Effects

- Run the example in an isolated directory. The test builds a local executable and sorts synthetic readings.
- Verify downstream assumptions before changing which values compare equal or appear first.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [f64::total_cmp](https://doc.rust-lang.org/std/primitive.f64.html#method.total_cmp)
- [Stable slice sorting](https://doc.rust-lang.org/std/primitive.slice.html#method.sort_by)

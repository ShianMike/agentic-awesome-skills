---
name: rust-indexmap-removal-order
description: Preserve Rust IndexMap iteration order when removing entries. Compare shift_remove and swap_remove, then verify the consumer's exact key sequence.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, indexmap, ordering, collections, testing]
---

# Rust IndexMap removal order

## When to Use

- Removing an entry from a Rust `IndexMap` changes the order of surviving rows, stages, or display items.
- A test compares two maps for equality and misses a visible iteration-order regression.
- A caller stores an index across updates and needs to understand which positions can move.

## Prerequisites

- Identify the map type, resolved `indexmap` version, and removal method.
- Find where consumers iterate the map or look up an entry by numeric index.
- Capture an order-sensitive input with a middle entry and at least two survivors after it.

## Workflow

1. **Reproduce the observed order.** Remove the middle entry through the normal API. Assert the return value and remaining key-value mappings. Then compare the ordered keys or pairs that the caller actually consumes.
2. **Inspect the removal operation.** `swap_remove` fills the removed slot with the last entry. `shift_remove` shifts later entries left and preserves their relative order. Check the corresponding entry or index methods if the call site uses those APIs.
3. **Choose the operation that matches the contract.** Use `shift_remove` for a single removal when survivor order matters. Use `swap_remove` for a caller that allows order changes and benefits from average constant time. For a batch removal with a predicate, consider `retain`, which preserves survivor order in one pass.
4. **Check stable identity separately.** Shifting changes the index of following entries. If consumers retain identifiers across edits, store stable keys or recompute positions after the mutation.
5. **Verify the next edits and consumer output.** Cover an absent key, existing-key update, and reinsertion in addition to middle removal. Compare the final ordered sequence rather than relying on map equality.

## Example

Run [Remove a workflow stage without reordering](references/remove-a-stage-without-reordering.md). Both maps have the same remaining mappings, but only the shifted removal yields the intended stage order. The fixture also checks moved indices, updates, reinsertion, and a batch filter.

## Limitations

- The fixture uses a small ordered map. Compare runtime cost on representative collection sizes when the removal path is hot.
- Stable relative ordering still allows numeric positions to change.
- This is an iteration-order contract. Ordering in a serialized format depends on the serializer and any subsequent transformations.

## Safety and Side Effects

- Run the fixture in a scratch Cargo project. It changes only synthetic maps and local build artifacts.
- Check users of stored positions before changing removal strategy.
- Verify exact output through any ordered consumer affected by the change.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [IndexMap::shift_remove](https://docs.rs/indexmap/latest/indexmap/map/struct.IndexMap.html#method.shift_remove)
- [IndexMap::swap_remove](https://docs.rs/indexmap/latest/indexmap/map/struct.IndexMap.html#method.swap_remove)
- [IndexMap::retain](https://docs.rs/indexmap/latest/indexmap/map/struct.IndexMap.html#method.retain)

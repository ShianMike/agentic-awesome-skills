---
name: rust-serde-json-stable-object-order
description: Stabilize Rust serde_json output when object insertion order changes byte comparisons or cache keys. Sort nested objects while preserving array order.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, serde-json, serialization, deterministic-output]
---

# Rust Serde JSON Stable Object Order

## When to Use

- Two equal JSON objects produce different serialized bytes in a Rust export, snapshot, or cache key.
- The build enables `serde_json/preserve_order` and nested objects keep source or insertion order.
- An application needs stable output bytes while retaining presentation order elsewhere.

## Prerequisites

- The input JSON, its ordered and unordered parts, and the byte-level consumer.
- The Cargo features active in the failing build.
- Two fixtures with identical values and different key order, including at least one nested object.

## 1. Locate the byte comparison boundary

- Compare parsed values before comparing their serialization. Equal values can serialize differently when their object insertion order differs.
- Check `cargo tree -e features -i serde_json` in the failing build. A dependency can enable `preserve_order` for the shared crate.
- Identify where byte stability matters, such as snapshot files or cache lookup. Preserve intentional human-facing order in paths that rely on it.
- Verify the application's policy for other byte differences including whitespace, numeric formatting, and duplicate keys.

## 2. Normalize object keys before serialization

- Use `Value::sort_all_objects()` on the parsed JSON value at the output boundary. It sorts nested objects, including objects inside arrays.
- Keep array element order intact. If the value is also used for display, normalize a copy or an owned value reserved for serialization.
- A top-level `Map::sort_keys()` only sorts that map. For nested data, verify normalization reaches descendants.
- Use a canonicalizer that implements the required specification when a signing protocol or cross-language byte contract demands one.

## 3. Prove the byte contract

- Parse the fixture variants and assert equality and divergent source-order bytes with `preserve_order` enabled.
- Assert the normalized bytes are exactly equal and match the expected compact output.
- Reorder an array and confirm serialization preserves the difference.
- Exercise the normal output or cache path if it adds an encoding layer or computes a key from the result.

## Example

Run [Compare bytes with reordered keys](references/compare-bytes-with-reordered-keys.md). It demonstrates the original byte divergence and proves recursive normalization leaves array order meaningful.

## Limitations

- This workflow stabilizes key order within the chosen Serde JSON encoding. A formal interchange format can impose additional Unicode, escaping, and number rules.
- Normalizing an owned copy uses memory, and sorting increases work with the number of keys. Measure representative large outputs when it matters.

## Safety and Side Effects

- Run the fixture in a scratch Cargo project. It uses synthetic data and writes local build artifacts.
- Changing serialization can change stored bytes and invalidate existing cache entries or snapshot comparisons. Verify callers that rely on the previous representation.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Data pipeline engineering](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/data-engineering-data-pipeline/SKILL.md)
- [Serde JSON Value::sort_all_objects](https://docs.rs/serde_json/latest/serde_json/value/enum.Value.html#method.sort_all_objects)
- [Serde JSON Map::sort_keys](https://docs.rs/serde_json/latest/serde_json/map/struct.Map.html#method.sort_keys)
- [RFC 8785 JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785.html)

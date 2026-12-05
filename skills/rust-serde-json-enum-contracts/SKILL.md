---
name: rust-serde-json-enum-contracts
description: "Use when Rust Serde accepts the wrong JSON enum variant, drops fields through an untagged fallback, or needs compatibility across wire versions."
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-01"
author: ShianMike
tags: [rust, serde, serde-json, enum, serialization, compatibility]
---

# Rust Serde JSON Enum Contracts

## When to Use

- Deserializing a JSON object into a Rust enum succeeds but chooses the wrong variant or drops a field.
- Two variants share some required keys and new producers add fields to one variant.
- A public JSON format needs stable variant names, validation rules, and a rollout path for older readers.

## Prerequisites

- Record the Serde and serializer crate versions. The fixture uses Serde 1.0.229 and serde_json 1.0.154.
- Collect representative producer payloads for every supported version, including invalid and ambiguous inputs.
- Identify which processes read or persist the JSON and which can tolerate unknown fields or variants.

## 1. Reproduce the selected variant

1. Decode the original payload, match the resulting enum variant, and compare its fields. Include payloads produced by an older or newer binary. A round trip through the current writer alone can miss incompatibilities.
2. For `#[serde(untagged)]`, check which variants accept the same input. Serde returns the first successful variant, and JSON object deserialization ordinarily ignores extra fields.
3. Check defaults and `Option` fields that allow one shape to accept another. Use a fixture with a field meaningful only to the more specific variant.

## 2. Make variant identity part of the wire format

1. For a new object-shaped JSON contract, use an internal tag such as `#[serde(tag = "kind", rename_all = "snake_case")]` or explicit names on each variant. If the existing contract has a nested payload or tuple data, consider an adjacent tag with `tag` and `content`.
2. Choose an unknown-field policy at the contract boundary. `deny_unknown_fields` catches field drift but also rejects additive fields from newer producers. It cannot be combined with `flatten`.
3. Keep variant renames compatible where required. Give the writer one canonical name and test every legacy alias the reader accepts. Treat an unknown variant as a distinct case with a documented reject or preserve policy.

```rust
#[derive(serde::Serialize, serde::Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case", deny_unknown_fields)]
enum Event {
    Status { id: u32 },
    Dispatch { id: u32, priority: u8 },
}
```

## 3. Test old and new payloads in rollout order

1. Assert the selected variant, required values, and exact JSON keys or tag. Compare parsed values so object key ordering is irrelevant.
2. Test an unknown tag, a tag with the wrong payload, and required fields that are missing. Test legacy messages before switching an existing producer to the tagged format.
3. Route legacy traffic by an explicit version or separate entry point if old shapes must remain supported. When a payload identifies the new format but fails validation, report that error. An automatic fallback to a permissive legacy decoder can hide the failure.

## Example

Run the [tagged-versus-untagged fixture](references/untagged-variant-shadowing.md). It proves that an untagged status message can absorb a dispatch request, then checks routing, serialization, and rejection with a tagged contract.

## Limitations

- This workflow targets Serde with JSON. Supported enum representations depend on the format and allocation features, and internal tags do not support tuple variants.
- Wire-format changes can break clients that already use an untagged contract. The fixture tests a new tagged format without migrating any stored messages or deployed readers.

## Safety and Side Effects

- The fixture uses synthetic JSON in memory. Cargo writes a local lockfile and build artifacts in the scratch project.
- Changing the model or producer changes a data contract. Validate fixtures for supported readers and retain original records during migration.

## Related Skills and Documentation

- For Rust workspace and dependency setup, see [Systems Programming Rust Project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md).
- For JSON persistence in Robius apps, see [Robius State Management](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/robius-state-management/SKILL.md).
- Serde documents [enum representations](https://serde.rs/enum-representations.html), [container attributes](https://serde.rs/container-attrs.html), and [variant attributes](https://serde.rs/variant-attrs.html).

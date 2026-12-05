---
name: rust-json-exact-integer-ids
description: Preserve exact Rust u64 IDs across JSON consumers that parse numbers as JavaScript Number. Verify a decimal-string wire format end to end.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, serde, json, javascript, interoperability]
---

# Rust JSON exact integer IDs

## When to Use

- A Rust API emits integer identifiers that pass through JavaScript before reaching storage or another service.
- An ID larger than the consumer's safe integer range changes after a JSON round trip.
- A new or versioned wire contract must preserve the full `u64` range.

## Prerequisites

- Trace every producer, parser, relay, and storage step for the field.
- Identify which consumers use binary64 numbers and which contract governs the JSON type.
- Obtain representative values near the safe integer boundary and at the Rust type's upper limit.

## Workflow

1. **Reproduce the first lossy boundary.** Serialize a known large ID with Rust, read it directly, then send the same bytes through the normal consumer. Compare the value after parsing and reserializing. The fixture runs this with Node's ordinary `JSON.parse` and `JSON.stringify`.
2. **Choose the field representation.** If all IDs fit the supported safe range, enforce that invariant at each producer. If a JSON field must carry the full `u64` range across ordinary JavaScript consumers, use a decimal string in the wire contract while keeping a typed integer inside Rust.
3. **Make the contract explicit.** Define the accepted digits and range. Use Serde field serialization and deserialization to enforce the format and reject extra representations when canonical IDs are required. Keep the value as text in JavaScript, or use `BigInt` when integer arithmetic is necessary and serialize the result as text.
4. **Verify both directions.** Test the largest safe JavaScript integer, the first commonly rounded value, the Rust type's maximum, and invalid or out-of-range strings. Assert JSON types and exact returned Rust values.
5. **Account for existing clients.** Coordinate any numeric-to-string field change with the API version and consumers. Check their schemas, storage types, and end-to-end read paths.

## Example

Run [Round-trip a 64-bit ID](references/round-trip-a-64-bit-id.md). A Rust integer is exact until it crosses the Node number parser. A Serde string field preserves the same ID, zero, and `u64::MAX`.

## Limitations

- The fixture covers unsigned IDs and ordinary JavaScript number parsing. Signed values and other JSON dialects need representative tests.
- Numeric tokens within the safe integer range remain usable when every relevant consumer honors that bound.
- A string ID has string ordering. Consumers that sort by numeric value need an appropriate comparison with exact arithmetic.

## Safety and Side Effects

- Run the fixture in an isolated Cargo project. It spawns one local Node process per round trip and uses only synthetic records.
- Verify persisted representations before migrating a public field so old and new clients read the intended identity.
- Use synthetic IDs in trace output and acceptance tests.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [JSON number interoperability](https://www.rfc-editor.org/rfc/rfc8259.html#section-6)
- [ECMAScript maximum safe integer](https://tc39.es/ecma262/multipage/numbers-and-dates.html#sec-number.max_safe_integer)
- [Serde field attributes](https://serde.rs/field-attrs.html)

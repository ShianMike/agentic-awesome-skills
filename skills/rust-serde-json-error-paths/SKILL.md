---
name: rust-serde-json-error-paths
description: Report nested Rust Serde JSON error paths while preserving strict single-document decoding. Verify error segments and reject trailing values.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, serde, json, diagnostics, testing]
---

# Rust Serde JSON error paths

## When to Use

- A JSON decode error in a nested Rust struct needs the field name and sequence position.
- A caller replaces `serde_json::from_str` with a wrapped deserializer to improve diagnostics.
- A single-document decoder must preserve rejection of extra input after the first valid value.

## Prerequisites

- Identify the typed structure and the public function that decodes it.
- Confirm the framing policy. This fixture expects one JSON document followed only by optional whitespace.
- Record which callers consume the error category, source position, or field path.

## Workflow

1. **Reproduce a nested type error.** Use a valid document shape with one wrong field in a sequence. Capture the current error category and source location.
2. **Track the field path during typed decoding.** Wrap the existing Serde deserializer with `serde_path_to_error::deserialize`. Preserve the underlying error along with its path. Use path segments if callers need a structured location.
3. **Preserve the complete-input boundary.** After a decoded value is available, call the underlying JSON deserializer's `end()` when the API expects a single document. Return that error separately from a field error when it concerns the input after the value.
4. **Verify both results.** Test a nested mismatch, valid data with trailing whitespace, and an extra JSON value. Compare the structured field path and category on the mismatch, then assert that the extra input is rejected.
5. **Exercise the normal caller.** Keep the application's existing limits, error mapping, and stream framing. For a stream intentionally containing several values, use its record boundaries and apply the check within each single-value record.

## Example

Run [Decode one complete report](references/decode-one-complete-report.md). The adapter reports the second job's retries field and preserves the original JSON data error. An explicit end check rejects a second document that the wrapped decode alone accepts.

## Limitations

- A path depends on what the target's Serde implementation exposes. Root or syntax errors may have a limited path.
- The fixture checks a string-backed JSON deserializer. Reader-backed framing, streamed records, and custom deserializers need their own cases.
- An end-of-document error refers to trailing input, so it has no field path in the decoded value.

## Safety and Side Effects

- Run the example in a scratch Cargo project. It writes scratch build artifacts and uses synthetic payloads.
- Review how errors are rendered before logging raw input or user-defined object keys.
- Maintain single-document validation at the existing input boundary when adding diagnostics.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [serde_path_to_error](https://docs.rs/serde_path_to_error/latest/serde_path_to_error/)
- [serde_json Deserializer::end](https://docs.rs/serde_json/latest/serde_json/struct.Deserializer.html#method.end)

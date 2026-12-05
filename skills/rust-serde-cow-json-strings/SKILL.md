---
name: rust-serde-cow-json-strings
description: Preserve borrowing for plain JSON strings in Rust Serde while accepting escaped strings. Verify Cow ownership and the input buffer lifetime.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-03"
author: ShianMike
tags: [rust, serde, serde-json, cow, allocation]
---

# Rust Serde Cow JSON strings

## When to Use

- A Rust parser switched string fields to `Cow<str>` and the hot path still returns owned values.
- Replacing `String` with `&str` rejects valid JSON strings containing escapes.
- A slice-based parser should reuse the input for plain strings while keeping decoded escape behavior.

## Prerequisites

- Identify the public parse entry point and the buffer whose data a result can borrow.
- Check the versions of Serde and serde_json. The example uses Serde 1.0.229 and serde_json 1.0.154.
- Use a plain string and a valid escaped string in separate fixtures. Decide whether parsed data is needed after the input buffer is freed or reused.

## 1. Inspect the input, deserializer, and field together

1. Trace calls to `from_str`, `from_slice`, or `from_reader`. Slice and string input can lend bytes to the result. `serde_json::from_reader` requires a type implementing `DeserializeOwned`.
2. For a derived `Cow<'a, str>` field, check that it opts in with `#[serde(borrow)]`. Inspect the actual `Cow` variant after deserialization.
3. Exercise decoding on an escape such as a JSON newline. A decoded string may need storage separate from the bytes originally present.
4. Test the decoded text on both paths. Equivalent characters can arrive with different ownership.

## 2. Preserve the owned fallback

- Use a borrowing view such as `#[serde(borrow)] message: Cow<'a, str>` while the parser holds the source buffer alive.
- Keep an owned representation at boundaries that store values longer than the input, move them to a task that outlives it, or reuse the backing buffer. Convert at the boundary that needs ownership.
- Keep the original reader entry point's contract. A borrowing view over a retained slice has different lifetime and memory behavior from an owned streaming parser.
- Use `&str` only if the accepted input contract and deserializer can always lend valid text for that field.

## 3. Test ownership and behavior separately

1. Assert `Cow::Borrowed` for an unescaped string from a retained slice and `Cow::Owned` for an escaped one.
2. Assert exact decoded values, including the decoded newline. Check the original representation's behavior before reporting any improvement.
3. When evaluating `&str`, include an escape fixture and verify the deserializer's actual result.
4. Profile the real parse path if the change is intended to improve throughput or allocation volume. A single borrowed field is evidence of representation, not a process-level benchmark.

## Example

[Borrow plain and own escaped strings](references/borrow-plain-and-own-escaped-strings.md) reproduces a `Cow` field that remains owned for a plain JSON string. The opt-in keeps the plain value borrowed and preserves the decoded owned value.

## Limitations

- The fixture covers a directly derived string field, two JSON inputs, and the serde_json slice deserializer.
- Nested wrappers, custom deserializers, other formats, and reader-based parsing need checks at their actual entry points.
- Borrowed views retain the underlying buffer. Ownership can be preferable when a small field must outlive a large payload.

## Safety and Side Effects

The example parses synthetic input in memory. Check lifetime and storage contracts before changing an existing parser API. Keep the accepted JSON behavior when adapting ownership.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md) covers general Rust engineering.
- [Robius State Management](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/robius-state-management/SKILL.md) covers persisted Rust application state.
- [Serde deserializer lifetimes](https://serde.rs/lifetimes.html), [Serde field attributes](https://serde.rs/field-attrs.html), and [serde_json from_reader](https://docs.rs/serde_json/latest/serde_json/fn.from_reader.html) describe the relevant input and lifetime contracts.

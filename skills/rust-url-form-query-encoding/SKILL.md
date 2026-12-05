---
name: rust-url-form-query-encoding
description: Prevent double encoding of Rust URL form query values. Pass raw pairs to the serializer and verify delimiters, Unicode, and repeated keys.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-03"
author: ShianMike
tags: [rust, url, query-string, percent-encoding, form-urlencoded]
---

# Rust URL form query encoding

## When to Use

- A Rust caller builds query pairs and the receiving parser sees escapes or plus signs in the decoded value.
- An encoder is called before `Url::query_pairs_mut().append_pair`.
- An API client must preserve raw delimiter characters, literal percent sequences, or repeated query keys.

## Prerequisites

- Locate the code that produces the value and the last boundary that serializes query pairs.
- Confirm the receiver interprets this query as `application/x-www-form-urlencoded`. Other protocols can assign different meaning to spaces, plus signs, or duplicates.
- Use the project's resolved `url` version. The example tests 2.5.9 on synthetic inputs.

## 1. Determine which layer owns encoding

1. Trace the value from the caller. Identify whether the input is a raw field, an already parsed value, or an encoded query component.
2. Inspect the final setter or serializer. `append_pair` form-encodes the key and value when writing them.
3. Check one receiver-side parse before changing the implementation. A value that still contains the first encoding's escapes after one parse went through more than one encoding boundary.
4. Include a literal percent sequence in the fixture so an extra decode cannot masquerade as a correct round trip.

## 2. Serialize each raw pair once

- Pass raw semantic values to `query_pairs_mut().append_pair` for form-style queries. Let it encode delimiters, non-ASCII text, and percent signs.
- For a query that carries multiple values per key, append each pair in the intended order. Keep existing query parameters unless the caller's contract calls for replacing them.
- When a prior layer supplies a complete encoded query string, decide whether the destination needs to preserve it or work with decoded pairs. Follow one representation through the boundary.
- Keep signed or canonical queries on their documented serialization path. Re-encoding may alter byte-level properties the recipient checks.

## 3. Verify parsed data and request shape

1. Test spaces, a literal plus, `&`, `#`, a literal percent sequence, and non-ASCII text.
2. Serialize and parse the actual URL. Assert the semantic pairs, duplicate-key order where required, and any existing fields.
3. Check that delimiters inside a value did not create additional pairs or a fragment.
4. Use the receiving parser or a local integration fixture when its behavior differs from the `url` crate.

## Example

[Round-trip raw query values](references/round-trip-raw-query-values.md) shows a previously encoded value remaining escaped after reparsing. Sending the raw value through one form serializer is enough to round-trip it and preserve a second value with the same key.

## Limitations

- The fixture uses Rust's `url` crate for both sides and makes no network request.
- Server frameworks can handle duplicate keys differently. Verify the endpoint contract.
- Path segments, OAuth signing, and canonical URL encodings have separate rules.

## Safety and Side Effects

Use synthetic values during testing and avoid writing real query secrets to logs. The fixture serializes and parses an inert URL in memory.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md) covers general Rust engineering.
- [API Design Principles](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/api-design-principles/SKILL.md) covers broader API contracts.
- [Rust url query_pairs](https://docs.rs/url/latest/url/struct.Url.html#method.query_pairs), [Rust url query_pairs_mut](https://docs.rs/url/latest/url/struct.Url.html#method.query_pairs_mut), and [form_urlencoded Serializer](https://docs.rs/form_urlencoded/latest/form_urlencoded/struct.Serializer.html#method.append_pair) describe parsing and serialization.

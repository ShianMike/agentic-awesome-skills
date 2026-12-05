---
name: rust-regex-literal-replacement
description: Preserve literal dollar signs in Rust regex replacements. Use NoExpand for replacement data and verify both literal output and intentional capture templates.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-02"
tags: [rust, regex, text, replacement, testing]
---

# Rust regex literal replacement

## When to Use

- A Rust regex replacement rewrites text such as `$1`, `$label`, or `$$` supplied by the caller.
- A missing capture silently removes part of the replacement string.
- A text transformation supports literal replacement values as well as capture-based templates.

## Prerequisites

- Identify the resolved `regex` version and the exact call to `replace`, `replace_all`, or `replacen`.
- Find where the replacement comes from and confirm whether that caller expects capture interpolation.
- Collect inputs with one match, several matches, and zero matches.

## Workflow

1. **Reproduce the altered replacement.** Use a matching input and a replacement that contains a numbered reference, a named reference, and a dollar sign. Compare the full output with the literal text the caller intended to insert.
2. **Inspect the replacement argument.** A string passed as a replacer interprets capture references. An unknown reference expands to an empty string, and a doubled dollar sign produces a single dollar sign. Keep the pattern and the replacement visible in separate variables when tracing the discrepancy.
3. **Pass literal text through `NoExpand`.** Wrap the value with `regex::NoExpand` at the replacement call. Use `NoExpand(replacement.as_str())` for a `String`. Retain the same first-match, all-match, or limited-match API.
4. **Verify deliberate capture expansion.** For a caller that depends on templates, keep string expansion and test its capture names and numbers. Use braces to mark the end of a reference when a suffix follows it.
5. **Assert complete output.** Check literal dollar sequences, several matches, and an input with no matches. Include every template path used by callers and verify where optional captures may be empty.

## Example

Run [Preserve literal replacement text](references/preserve-literal-replacement-text.md). It shows a configured value changing under capture expansion, then verifies literal replacement of two matches and a separate capture-based rewrite.

## Limitations

- The fixture uses the Rust `regex` crate on UTF-8 strings. Other regex engines can use different replacement syntax.
- `NoExpand` controls replacement text. Pattern matching and match boundaries still follow the compiled regex.
- The fixture checks output bytes. Measure throughput separately when replacement is on a hot path.

## Safety and Side Effects

- Run the example in an isolated Cargo project. It writes local build artifacts and uses synthetic text.
- Preserve each caller's replacement contract when switching between literal and template inputs.
- Test the existing match count and delimiters before applying a rewrite to stored text.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [Rust regex NoExpand](https://docs.rs/regex/latest/regex/struct.NoExpand.html)
- [Rust regex replacement syntax](https://docs.rs/regex/latest/regex/struct.Regex.html#method.replace)

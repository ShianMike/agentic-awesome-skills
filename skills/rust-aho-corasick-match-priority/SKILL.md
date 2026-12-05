---
name: rust-aho-corasick-match-priority
description: Choose Rust aho-corasick matching semantics for overlapping tokens. Verify pattern IDs, byte ranges, and the compatibility of streaming calls.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, aho-corasick, text, matching, testing]
---

# Rust Aho-Corasick match priority

## When to Use

- A Rust automaton selects a short token that also prefixes a longer token.
- A caller needs priority by pattern order or the longest match at the earliest start.
- A matcher change must preserve its overlapping or streaming search entry points.

## Prerequisites

- Identify the matcher's resolved crate version, pattern ordering, and search methods.
- Determine which policy the caller needs for ambiguous matches.
- Prepare an input where two patterns start at the same byte and at least one other pattern overlaps.

## Workflow

1. **Reproduce the result as an ID and byte range.** Compile the same pattern sequence the caller uses. Assert the selected pattern ID, start, and end. Include an input with a short token that prefixes a longer one.
2. **Record the required precedence.** `Standard` returns matches as the automaton finds them. `LeftmostFirst` chooses the earliest start and then uses pattern list priority. `LeftmostLongest` chooses the earliest start and longest match at that start.
3. **Choose APIs that support the policy.** Use the required match kind explicitly in the builder. Overlapping search and the crate's streaming search use `Standard`. Check the fallible search methods before changing a matcher shared by several consumers.
4. **Check caller output.** Assert exact IDs and spans, then verify the replacements or records produced from them. If the policy follows pattern order, test reordering a prefix pair and preserve that order in configuration.
5. **Verify representative boundaries.** Test a single match, competing matches, no match, and multi-byte text when the caller slices the result. Treat reported offsets as bytes.

## Example

Run [Verify overlapping token selection](references/verify-overlapping-token-selection.md). The fixture contrasts three match kinds on a prefix collision, checks that pattern order affects leftmost-first matching, and exercises supported overlap and streaming APIs.

## Limitations

- The fixture uses a small ASCII pattern list and an in-memory input. Unicode boundary rules and normalization need caller-specific tests.
- Longest matching applies at the selected leftmost start. A later occurrence can be longer.
- The streaming check uses a small input. Chunk and I/O behavior under real workloads needs separate testing.

## Safety and Side Effects

- Run the example in a scratch Cargo project. It writes local build artifacts and reads only synthetic input.
- Check that the selected match kind works with each existing search method before deploying a shared matcher change.
- Verify byte ranges before using them to slice or rewrite caller-provided strings.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [MathGuard](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/mathguard/SKILL.md) for algorithm selection.
- [Aho-Corasick MatchKind](https://docs.rs/aho-corasick/latest/aho_corasick/enum.MatchKind.html)
- [Aho-Corasick search methods](https://docs.rs/aho-corasick/latest/aho_corasick/struct.AhoCorasick.html)

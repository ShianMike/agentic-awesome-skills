---
name: rust-unicode-display-columns
description: Map Rust UTF-8 byte offsets to terminal display columns for diagnostics. Handle tabs, wide characters, combining marks, and emoji clusters without invalid slicing.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, unicode, terminal, diagnostics]
---

# Rust Unicode Display Columns

## When to Use

- A Rust CLI caret or underline shifts when the source line contains tabs or non-ASCII text.
- A parser returns UTF-8 byte offsets and the renderer positions labels in terminal columns.
- A highlight cuts a combining sequence or emoji cluster.

## Prerequisites

- The parser's offset unit and the original UTF-8 source buffer.
- The renderer's tab width, line prefix, and terminal width policy.
- Fixtures containing a wide character, a decomposed character, an emoji sequence, and a tab.

## 1. Locate the source offset

- Keep offsets in the parser's original byte coordinates through span calculations. Translate to a line-relative byte offset using the same source buffer.
- Validate the range with `str::get` before slicing. Report or deliberately adjust offsets that split a Unicode scalar.
- If a highlight must align to a user-perceived character, check extended grapheme boundaries on the full line with `grapheme_indices(true)`.
- Apply the same boundary policy to both ends of a range. Decide whether an interior position is rejected or expanded to a grapheme boundary.

## 2. Convert the validated prefix to columns

- Use a string-width implementation such as `UnicodeWidthStr::width` for each uninterrupted run of text. A sum of scalar widths can overcount a joined emoji.
- Advance each tab to the next stop from its actual column. Use the same tab policy for the rendered line and the marker, including any leading gutter that affects terminal tab stops.
- Keep color escape sequences in the rendering layer and measure the visible source text. Apply control-character escaping before measuring any representation that displays escape notation.
- Confirm the terminal's policy for ambiguous-width characters and emoji. Match the chosen width model to the application's supported output.

## 3. Verify alignment and boundaries

- Check exact byte offsets, scalar counts, and computed columns on a synthetic mixed line.
- Assert offsets within a multi-byte UTF-8 character and inside a grapheme are handled according to the boundary policy.
- Exercise line start, line end, and tabs that follow a wide character when testing the real renderer.
- Validate the rendered caret in a supported terminal when wrapping, right-to-left text, or terminal-specific width affects placement.

## Example

Run [Locate a terminal caret](references/locate-a-terminal-caret.md). It compares a byte offset, scalar count, and display column, then checks invalid and interior offsets.

## Limitations

- The fixture models a single logical line starting at column zero with fixed tab stops and a particular Unicode width library.
- Terminal versions, bidirectional display, wrapping, and ANSI styling need separate integration checks.

## Safety and Side Effects

- Run the fixture in a scratch Cargo project. It uses synthetic text and writes local build artifacts.
- Preserve source bytes and parser spans when adapting a renderer. Apply any outward grapheme adjustment to displayed markers.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Error diagnostics and analysis](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/error-diagnostics-error-analysis/SKILL.md)
- [unicode-width counted sequences](https://docs.rs/unicode-width/0.2.3/unicode_width/)
- [unicode-segmentation grapheme indices](https://docs.rs/unicode-segmentation/1.13.3/unicode_segmentation/trait.UnicodeSegmentation.html#tymethod.grapheme_indices)
- [Rust str::get](https://doc.rust-lang.org/std/primitive.str.html#method.get)

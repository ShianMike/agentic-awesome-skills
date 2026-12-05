---
name: sticky-table-headers
description: "Keep table headers visible while long data tables scroll: position: sticky on thead cells with borders that survive sticking. Use when users lose the column names mid-table."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [tables, sticky, css, scrolling, usability, frontend]
---

# Sticky table headers

## Overview

In a long data table, the header row scrolls out of view and by row 30 nobody remembers which column is which. This skill pins the header with `position: sticky` on the `th` cells (not the `thead` — table-internal boxes don't stick reliably), compensates the border that sticky elements visually lose (`box-shadow` instead of a collapsing `border-bottom`), keeps the table a real table (no wrapper-grid rewrites), and keeps the column stack aligned. A runnable browser fixture scrolls a 60-row table and measures that the header stays at the top of the scroll container with its separator visible and its cells still aligned with the data columns — against a plain baseline where the header scrolls away.

## When to Use

- A data table is taller than the viewport (or sits in a scrollable panel) and the columns are not self-evident.
- A review reports "I can't tell which column is which once I scroll".
- Use this skill for header stickiness in a normal table. Responsive reflow to cards is `responsive-data-tables` (pending contributor skill); sortable headers are a separate pattern; page-level sticky chrome and `scroll-padding` belong to `better-layout`; wide tables inside a horizontal scroller pair with `keyboard-scrollable-regions` (pending).

## Prerequisites

- The table markup (one `thead` row, `scope="col"` on each `th`) and the scroll container: either the page (header sticks to the viewport top) or an `overflow` panel (header sticks to the panel top).
- A browser automation runner such as Playwright to scroll and measure geometry. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Decide the containing box that scrolls (page or panel) — the sticky offset is measured against it. Confirm the header background is opaque enough that rows sliding under it do not show through.

### 2. Implement the sticky header

- Apply `position: sticky; top: <offset>` to the `th` cells (with `background` and `z-index`), not to `thead` or `tr`: table-internal row-group boxes ignore sticky positioning in several engines. The offset is `0` for a panel, or the sticky page header's height when one exists.
- Borders: sticky elements can't draw a collapsing bottom border reliably. Use `border-collapse: separate` with `border-spacing: 0` and paint the separator with `box-shadow: inset 0 -1px 0 <line>` on the sticky cells so the line survives sticking.
- Keep `background` on the `th` (a transparent header lets rows show through) and keep the table layout intact — do not convert the table to a CSS grid just to stick a header.
- If the table is inside a horizontal scroller too, stick within that panel's coordinates; verify both axes after changing anything.

### 3. Verify the result

Run the reference fixture's Playwright script. It scrolls the table past the header and measures: the header cells' bounding boxes stay pinned at the scroll container's top while data rows move beneath them; the separator is still painted (box-shadow, not a lost border); header and data columns remain x-aligned after scrolling; and no page-level horizontal overflow appears. Report any assertion not measured.

## Examples

```text
User request: "Our 200-row invoice table loses its column names as soon as you scroll."
Inputs: the table markup; page-level scrolling; Playwright 1.x with a local Chromium.
Expected result: after scrolling 1500px the header row is still at the viewport top with a visible separator and aligned columns; all fixture assertions pass.
```

The runnable fixture, the plain baseline, and the exact commands are in [verify-sticky-headers.md](references/verify-sticky-headers.md).

## Limitations

- Covers a single sticky header row on a one-level table. Multi-level headers, sticky first columns, sticky footer rows, and per-section repeated headers need their own offsets and are not exercised.
- The fixture measures geometry in headless Chromium; Safari's table sticky behavior historically lags and is not verified.
- Sticky headers add value only for long tables; a 6-row table with a sticky header is noise — skip the pattern there.
- Passing the fixture does not certify the whole table's usability; only the measured stickiness, separator, alignment, and overflow are established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`position: sticky`](https://developer.mozilla.org/en-US/docs/Web/CSS/position#sticky), [CSS table styling borders](https://developer.mozilla.org/en-US/docs/Web/CSS/border-collapse)
- Related skills: `responsive-data-tables` (pending), `keyboard-scrollable-regions` (pending), `better-layout`, `better-ui`

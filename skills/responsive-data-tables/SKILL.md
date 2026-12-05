---
name: responsive-data-tables
description: "Make HTML data tables usable on narrow viewports: stack rows into labeled cards below a breakpoint without horizontal overflow. Use when a table overflows or clips on mobile."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [responsive, tables, css, mobile, accessibility, layout, frontend]
---

# Responsive data tables

## Overview

Turn a wide HTML data table into a stack of labeled cards below a breakpoint using one copy of the markup. Each cell displays its column header from a `data-label` attribute via `::before`, and the real `<thead>` remains in the DOM with its content visually clipped. Above the breakpoint the table renders as a normal aligned grid. A runnable browser fixture measures both layouts: per-cell labels and no horizontal overflow with a long value at 375px, plus column alignment and no mobile labels at 1280px. A naive wide-table baseline demonstrates the page overflow.

## When to Use

- A data table (records, rates, schedules) is too wide for phone viewports and currently pinches, clips, or drags the whole page sideways.
- The design asks for "cards on mobile, table on desktop" from one markup source.
- Use this skill for the table's responsive presentation. For dashboard data grids, sticky headers, sorting and filtering behavior use component-library skills (`react-ui-patterns`, `angular-ui-patterns`); for prose tables that fit, keep the plain table; for general spacing and RTL direction issues see `better-layout`.

## Prerequisites

- The table's column headers (they become the card labels) and the collapse breakpoint (the fixture uses 720px).
- A browser automation runner such as Playwright for the geometry checks. No network, accounts, or external services; fixture data is synthetic.

## How It Works

### 1. Establish the inputs

Read the table: one header row, the header texts, and the cell structure. Confirm every data cell maps 1:1 to a header; tables with `colspan`, nested headers, or multi-level groupings need a per-case plan and are out of scope. Pick the breakpoint from the design and record it.

### 2. Implement the responsive layout

- Add `data-label="<header text>"` to each cell, or emit it from the template/loop that renders them, so labels and headers cannot drift apart.
- Below the breakpoint, use `table, thead, tbody, tr, td { display: block }`, visually hide `thead` with the absolute 1px clip pattern, and give each row card styling. Use `td::before { content: attr(data-label) }` and flex `space-between` to position each label beside its value.
- Wrap the value in a child element so it can be styled as a flex item. Set `min-width: 0` and `overflow-wrap: anywhere` on both that element and `td::before` so long values and labels can wrap within the cell. Verify with a long unbroken value.
- Above the breakpoint: normal `display: table` layout, `::before` content suppressed (`content: none`), and cell text left alone. Scope all mobile rules inside the `max-width` media query so a wide viewport is untouched.
- Do not rely on a wrapping `overflow-x: auto` as the only mobile strategy: it keeps rows wider than the viewport and hides columns behind a swipe nobody discovers.

### 3. Verify the result

Run the reference fixture's Playwright script. At 375px it checks that the rows stack within the viewport, the long value wraps inside its cell, and the page has no horizontal overflow. It compares the rendered `::before` label in every row with its corresponding header in the visually clipped `thead`. At 1280px it checks that the table and aligned headers are visible and the mobile labels are suppressed. Report the engines and assertions actually tested.

## Examples

```text
User request: "Our pricing table is unreadable on phones — users scroll sideways and miss the Plan column entirely."
Inputs: the table markup, header texts, breakpoint 720px; Playwright 1.x with a local Chromium.
Expected result: at 375px no horizontal overflow, every cell prefixed with its header label, rows stacked as cards; at 1280px aligned table columns with no labels; all fixture assertions pass.
```

The runnable fixture, the overflowing baseline, and the exact commands are in [verify-responsive-table.md](references/verify-responsive-table.md).

## Limitations

- Covers simple one-header-row tables with 1:1 cell-to-header mapping. `colspan`, `rowspan`, multi-level headers, sticky first columns, inline editing, and sortable headers need their own patterns and are not covered.
- The stacked layout is a visual transformation; complex screen-reader table navigation (header-cell associations in browse mode) is not asserted by the fixture and should be checked with a real screen reader if it is a requirement.
- The fixture tests one table at 375px and 1280px in headless Chromium; intermediate widths, WebKit and Firefox, and right-to-left layouts are not measured.
- Passing the fixture does not certify every viewport; only the measured behaviors at the tested widths are established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against synthetic local fixtures: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`display`](https://developer.mozilla.org/en-US/docs/Web/CSS/display), [`content`](https://developer.mozilla.org/en-US/docs/Web/CSS/content), [`table`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/table)
- W3C WAI: [Tables tutorials](https://www.w3.org/WAI/tutorials/tables/) and the visually-hidden pattern
- Related skills: `better-layout`, `better-accessibility`, `react-ui-patterns`, `angular-ui-patterns`

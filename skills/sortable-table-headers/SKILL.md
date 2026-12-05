---
name: sortable-table-headers
description: "Make table columns sortable with buttons in the header, aria-sort state, and keyboard-verified order changes. Use when users must sort data tables without a component library."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [tables, sorting, aria-sort, keyboard, accessibility, frontend]
---

# Sortable table headers

## Overview

A sortable column needs three things working together: a real `<button>` inside each `th` so the sort is keyboard-operable, `aria-sort` on the header cells so assistive tech announces the current order, and a deterministic comparator that actually re-orders the rows. The naive version — a click handler on the `th` itself — is invisible to keyboards and announces nothing. A runnable browser fixture sorts a table by clicking and by keyboard Enter, and measures: `aria-sort` tracks the active column and direction, the first data row reflects the expected order, and Enter on the focused header button sorts. A `th`-click baseline fails all three.

## When to Use

- A data table must be sortable by its columns and the project is not using a component library that ships this.
- An audit reports sorting unreachable by keyboard or missing `aria-sort`.
- Use this skill for column sorting. Sticky headers pair as a separate concern (`sticky-table-headers`, pending contributor skill); pagination, filtering, and server-side sorting are out of scope; component-library tables (`react-ui-patterns`, `shadcn`) already implement this pattern.

## Prerequisites

- The table markup, the column that sorts, and the value type (string vs number) for the comparator.
- A browser automation runner such as Playwright to click, press Enter, and read row order and attributes. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Choose the sortable column(s) and the sort key for each (raw text is often enough; numbers need numeric comparison, not lexicographic). Decide the initial direction on first activation (ascending) and the toggle order (ascending → descending → ascending).

### 2. Implement the sort

- Put a `<button type="button">` inside each sortable `th` with the visible label; the button carries the interaction, the `th` carries the state: set `aria-sort="ascending"`/`"descending"` on exactly the active `th`, and remove the attribute from the others (no third "none" value in HTML — absence means not sorted).
- Sort with a comparator over the cell values; use `localeCompare` for strings and numeric difference for numbers. Re-attach the rows in the new order in one DOM operation.
- Add a visible direction indicator (arrow character or icon) in the button that flips with the state, so the order is perceivable without color or assistive tech.
- Do not put the click handler on the `th`: that is the classic keyboard trap. The button is what makes Enter/Space work.

### 3. Verify the result

Run the reference fixture's Playwright script. It sorts by clicking the header button and measures the first data row and `aria-sort` in both directions; then it focuses the button and sorts with Enter to confirm keyboard operation; then it checks the inactive header carries no `aria-sort`. Report any column not exercised.

## Examples

```text
User request: "Our leaderboard table should be sortable by score, but right now it's just static markup."
Inputs: the table with a numeric score column; Playwright 1.x with a local Chromium.
Expected result: clicking (or Enter on) the Score header sorts ascending then descending, aria-sort tracks the active header, and the first row shows the expected value; all fixture assertions pass.
```

The runnable fixture, the th-click baseline, and the exact commands are in [verify-sortable-headers.md](references/verify-sortable-headers.md).

## Limitations

- Covers single-column client-side sorting of an in-memory table. Multi-column sorts, server-driven sorting with loading states, stable-sort tie-breaking beyond `localeCompare`'s, and pagination interactions are not exercised.
- The fixture measures order via the first row and `aria-sort` — not real screen-reader announcements (which vary) or visual design quality of the indicator.
- Non-English collation is delegated to `localeCompare`; locale-sensitive edge cases are not asserted.
- Passing the fixture does not certify the whole table; only the measured column and order are established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- WAI-ARIA Authoring Practices Guide: [Grid and table sort examples](https://www.w3.org/WAI/ARIA/apg/patterns/table/), [`aria-sort`](https://www.w3.org/TR/wai-aria-1.2/#aria-sort)
- MDN: [`aria-sort`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-sort), [`<th>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/th)
- Related skills: `sticky-table-headers` (pending), `responsive-data-tables` (pending), `react-ui-patterns`, `shadcn`

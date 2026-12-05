---
name: keyboard-scrollable-regions
description: "Make overflow scrollers keyboard-operable: tabindex=0, role=region with a label, visible focus, arrow-key scrolling. Use when a card strip or code block can't be reached without a mouse."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [keyboard, scrolling, carousels, accessibility, css, frontend]
---

# Keyboard-scrollable regions

## Overview

A `div` with `overflow-x: auto` is announced to screen readers as an unnamed group, and whether the keyboard can operate it depends on the engine: current Chromium happens to focus scroll containers on Tab, while Firefox and Safari historically do not — so keyboard users are stranded or lost depending on the browser. This skill makes every scroller a named, focusable region deterministically — `tabindex="0"`, `role="region"` with an `aria-label`, a visible `:focus-visible` ring, and `overscroll-behavior: contain` so the page behind does not scroll away. A runnable browser fixture measures the whole path: Tab reaches the scroller, arrow keys actually scroll it, the region is named, and the page behind stays put — and demonstrates the naive unnamed scroller that assistive tech cannot identify.

## When to Use

- A card strip, code block, comparison table, or media row scrolls horizontally and keyboard users cannot reach or move it.
- A review reports an unnamed `role`-less scroll container in an audit, or keyboard scrolling works in one browser but not another.
- Use this skill for making existing scrollers keyboard-operable. Overlay scroll containment rules live in `better-ui`; carousels with autoplay, buttons, and slide semantics are a different component (see `slideshow`); long data tables that should reflow instead of scrolling are `responsive-data-tables` (pending contributor skill).

## Prerequisites

- The scroller markup and what it contains (cards, code, a wide table) and a short name describing the group ("Featured courses").
- A browser automation runner such as Playwright to drive Tab and arrow keys and read `scrollLeft`. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Find every element with `overflow: auto`/`scroll` that holds more than the visible area. For each, write a name a user would recognize — "Release highlights", "Comparison table", not "scroller" or the class name.

### 2. Implement the operable region

- Add `tabindex="0"`, `role="region"`, and `aria-label="<name>"` to the scroller so it becomes a tab stop with an announced name. Do not put `tabindex` on the children.
- Style the keyboard state: `:focus-visible { outline-offset: -2px }` (or a ring inside the border) so the ring is visible on the scroller without shifting layout. Never remove the outline without a replacement.
- Keep native behavior: once focused, arrow keys, PageUp/PageDown, Home/End scroll the region without extra JS. Add `overscroll-behavior: contain` so scrolling past the ends does not chain to the page.
- Scrollbar visibility is a design choice, but keyboard operability is not: if content overflows, the region must be reachable and operable by keyboard, or the content must not overflow (reflow instead).

### 3. Verify the result

Run the reference fixture's Playwright script. It measures: Tab from the page start reaches the scroller; the region exposes `role="region"` and a non-empty `aria-label`; ArrowRight increases `scrollLeft` and ArrowLeft decreases it; the focused scroller's outline is not `none`; and the page itself gains no horizontal overflow. Report any assertion not measured.

## Examples

```text
User request: "Keyboard users can't scroll our featured-courses strip — they just skip over it."
Inputs: the card strip markup and a short region name; Playwright 1.x with a local Chromium.
Expected result: Tab stops on the strip, arrows scroll it, the region is announced by name, and the page behind does not scroll; all fixture assertions pass.
```

The runnable fixture, the unreachable baseline, and the exact commands are in [verify-scroll-regions.md](references/verify-scroll-regions.md).

## Limitations

- Covers plain scrollable regions. True carousels (slide roles, prev/next buttons, autoplay pausing), virtualized scrollers, and drag-to-scroll gestures are not exercised.
- The fixture measures tab reachability, arrow scrolling, naming, and containment — not real screen-reader output or scroll momentum. Current Chromium focuses scroll containers without `tabindex`; keep the attribute anyway so Firefox and Safari behave the same.
- `tabindex="0"` adds a tab stop: on pages with many scrollers this lengthens tab order; grouping or making content non-overflowing may be the better fix and is a design decision outside this skill.
- Passing the fixture does not certify every scroller on the page; only the measured region is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against synthetic local fixtures: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- WAI-ARIA Authoring Practices Guide: [Scrollable region discussion](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/) and WAI tutorial [carousel/scrollable regions](https://www.w3.org/WAI/tutorials/carousels/)
- MDN: [`tabindex`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex), [`overscroll-behavior`](https://developer.mozilla.org/en-US/docs/Web/CSS/overscroll-behavior), [`aria-label`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-label)
- Related skills: `better-ui`, `better-accessibility`, `slideshow`, `responsive-data-tables` (pending)

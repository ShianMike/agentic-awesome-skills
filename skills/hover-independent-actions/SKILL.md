---
name: hover-independent-actions
description: "Make hover-revealed actions reachable by keyboard and touch: show on :focus-within, always show under (hover: none), and verify with a browser fixture. Use when row actions appear only on mouse-over."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [keyboard, pointer, hover, touch, accessibility, css, frontend]
---

# Hover-independent actions

## Overview

Actions that appear only when a mouse pointer hovers over their row or card are invisible to keyboard users (the control is focusable but cannot be seen) and to touch users (there is no hover to reveal them). This skill adds the two missing reveal paths — `:focus-within` for keyboard focus and an always-visible rule under `@media (hover: none)` for touch — keeps the browser's focus ring, and verifies all three input paths in a real browser. A runnable fixture measures the reveal state under keyboard focus, mouse hover, and emulated touch, and demonstrates the hover-only baseline that strands keyboard and touch users.

## When to Use

- Row, card, or image-overlay actions (edit, delete, copy link) are hidden until hover, and a review reports keyboard or mobile users cannot reach them.
- A QA bug says "tab focus disappears" on a list, or "no way to edit on mobile".
- Use this skill for reveal behavior of already-existing controls. For disclosure menus, hamburger navs, and popups see `responsive-nav-disclosure` and the dialog guidance in `better-accessibility`; for hit-area sizing rules see `better-accessibility`'s hit-areas reference; for hover animations as motion design see `improve-animations`.

## Prerequisites

- The list, table, or card grid whose actions reveal on hover, and the actions' markup (real focusable elements: `<a>`, `<button>`).
- A browser automation runner such as Playwright that can drive keyboard focus, mouse hover, and `(hover: none)` media emulation. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Find every `:hover` rule that reveals or enables controls. For each, identify the interactive elements inside the revealed region and confirm they remain in the tab order even while visually hidden (opacity- or visibility-hidden elements usually are — that is exactly the bug: invisible focus).

### 2. Add the missing reveal paths

- Duplicate the hover reveal for keyboard: `.row:hover .actions, .row:focus-within .actions { … }` so the actions appear when anything inside the row has focus. Keep them visible for the whole focus stay, not a transition flash.
- Add a touch fallback: under `@media (hover: none)`, render the actions permanently visible — touch devices have no hover to trigger the reveal.
- Do not `display: none` the actions for non-hover users as the "fix": that removes the controls entirely instead of making them reachable. Keep the elements in the accessibility tree and visible on their own triggers.
- Keep the browser `:focus-visible` ring on the revealed controls; never pair a hover reveal with `outline: none`.

### 3. Verify the result

Run the reference fixture's Playwright script. It measures the actions' computed opacity in three states: focused by keyboard Tab (must be visible), under mouse hover (must be visible), and under emulated `(hover: none)` with no pointer (must be visible). It also checks the revealed control keeps a non-`none` focus outline. Report any input path not tested.

## Examples

```text
User request: "Our file list shows Rename and Delete only on hover. Keyboard users tab into invisible links and mobile users see nothing."
Inputs: the file list markup with hover-revealed actions; Playwright 1.x with a local Chromium.
Expected result: actions are visible under keyboard focus, mouse hover, and (hover: none) touch emulation, with a visible focus outline; all fixture assertions pass.
```

The runnable fixture, the hover-only baseline, and the exact commands are in [verify-hover-actions.md](references/verify-hover-actions.md).

## Limitations

- Covers reveal behavior of controls inside a repeated container (row/card). Whole-page overlays, tooltips with delays, drag-to-reveal gestures, and long-press menus are not covered.
- The fixture emulates `(hover: none)` via media emulation; it does not drive a real finger on a real touch device, and hybrid devices (mouse + touchscreen) may match either media feature in practice.
- The assertions measure visibility (opacity) and focusability, not whether the revealed design is discoverable; permanently visible actions may be the better design decision and is out of scope.
- Passing the fixture does not certify every input method; only keyboard focus, mouse hover, and emulated no-hover are established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against synthetic local fixtures: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`:focus-within`](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-within), [`@media (hover)`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/hover), [`:hover`](https://developer.mozilla.org/en-US/docs/Web/CSS/:hover)
- WCAG 2.2: [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html), [2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)
- Related skills: `responsive-nav-disclosure`, `better-accessibility`, `improve-animations`, `fixing-accessibility`

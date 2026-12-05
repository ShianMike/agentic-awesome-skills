---
name: hover-independent-actions
description: "Reveal row actions on keyboard focus and keep them visible on touch-only and hybrid devices. Use when actions appear only on mouse hover."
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

Actions that appear only when a mouse pointer hovers over their row or card can be invisible to keyboard and touch users. This skill adds `:focus-within` for keyboard focus and an always-visible rule when the primary input cannot hover or any pointer is coarse. A runnable fixture checks the focus ring and reveal behavior with keyboard, mouse, touch-only, and hybrid input emulation and demonstrates the hover-only baseline.

## When to Use

- Row, card, or image-overlay actions (edit, delete, copy link) are hidden until hover, and a review reports keyboard or mobile users cannot reach them.
- A QA bug says "tab focus disappears" on a list, or "no way to edit on mobile".
- Use this skill for reveal behavior of already-existing controls. For disclosure menus, hamburger navs, and popups see `responsive-nav-disclosure` and the dialog guidance in `better-accessibility`; for hit-area sizing rules see `better-accessibility`'s hit-areas reference; for hover animations as motion design see `improve-animations`.

## Prerequisites

- The list, table, or card grid whose actions reveal on hover, and the actions' markup (real focusable elements: `<a>`, `<button>`).
- Playwright with local Chromium to drive keyboard focus, mouse hover, and touch input under touch-only and hybrid pointer media conditions. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Find every `:hover` rule that reveals or enables controls. Identify what hides the controls at rest. An element hidden with `opacity: 0` can still receive focus. A control hidden with `visibility: hidden` or `display: none` cannot receive focus to trigger `:focus-within`. Replace that hiding mechanism with opacity or use a visible, keyboard-accessible control to reveal the actions.

### 2. Add the missing reveal paths

- Duplicate the hover reveal for keyboard: `.row:hover .actions, .row:focus-within .actions { … }` so the actions appear when anything inside the row has focus. Keep them visible for the whole focus stay, not a transition flash.
- Keep actions visible under `@media (hover: none), (any-pointer: coarse)`. The second condition includes hybrid devices where the primary pointer can hover and a touchscreen is also available.
- Keep the browser `:focus-visible` ring on the revealed controls; never pair a hover reveal with `outline: none`.

### 3. Verify the result

Run the reference fixture's Playwright script. It checks that Tab reaches and reveals the action with a nonzero, nontransparent focus outline, mouse hover reveals actions, and actions are already visible and can be tapped in both touch-only and hybrid media conditions. Report any input path left untested.

## Examples

```text
User request: "Our file list shows Rename and Delete only on hover. Keyboard users tab into invisible links and mobile users see nothing."
Inputs: the file list markup with hover-revealed actions; Playwright 1.x with a local Chromium.
Expected result: actions appear under keyboard focus and mouse hover, stay visible in touch-only and hybrid conditions, and have a visible keyboard focus outline.
```

The runnable fixture, the hover-only baseline, and the exact commands are in [verify-hover-actions.md](references/verify-hover-actions.md).

## Limitations

- Covers reveal behavior of controls inside a repeated container (row/card). Whole-page overlays, tooltips with delays, drag-to-reveal gestures, and long-press menus are not covered.
- The fixture uses Chromium touch emulation and a Chromium-specific hybrid media configuration. Check physical touch and hybrid devices separately.
- The assertions measure visibility, focus, and synthetic activation. Evaluate discoverability and focus-indicator contrast on the actual page.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against synthetic local fixtures: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`:focus-within`](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-within), [`visibility`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/visibility), [`:hover`](https://developer.mozilla.org/en-US/docs/Web/CSS/:hover)
- W3C Media Queries Level 4: [Primary and any pointer capabilities](https://www.w3.org/TR/mediaqueries-4/#any-input)
- WCAG 2.2: [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html), [2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)
- Related skills: `responsive-nav-disclosure`, `better-accessibility`, `improve-animations`, `fixing-accessibility`

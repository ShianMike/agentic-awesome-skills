---
name: gesture-alternative-controls
description: "Give swipe-only and drag-only interfaces real alternatives: visible buttons and keyboard paths to the same result. Use when actions exist only behind a gesture."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [gestures, touch, keyboard, accessibility, interaction, frontend]
---

# Gesture alternative controls

## Overview

A swipe that only works with a touchscreen and a drag that only works with a mouse exclude everyone else. Every gesture-initiated action needs a non-gesture path to the same result: visible buttons (prev/next, move up/down), keyboard-operable controls, and state that stays reachable. The swipe stays — it is a convenience, not the mechanism. A runnable fixture proves the duality on a horizontal card strip: a horizontal swipe (trackpad-style wheel) moves it, and the visible prev/next buttons and the keyboard Enter path reach the same positions — against a swipe-only baseline where buttons do not exist and keyboard users are stranded.

## When to Use

- A carousel, sortable list, or drawer can only be operated by swiping or dragging.
- An audit reports gesture-only actions (WCAG 2.5.1 requires a pointer-gesture alternative; 2.1.1 requires a keyboard path).
- Use this skill for adding alternatives to gesture interfaces. Making an existing scroller keyboard-focusable is `keyboard-scrollable-regions` (pending contributor skill); drag-and-drop reorder semantics are their own APG pattern; `better-accessibility` catalogs the drag rule ("add a single-pointer path to the same result").

## Prerequisites

- The gesture interaction (what it does: scroll, reorder, reveal) and its equivalent discrete action (buttons, menu commands).
- A browser automation runner such as Playwright that can drag with a mouse and click buttons. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

For each gesture, name the outcome it produces ("moves the strip to the next card", "reveals delete"). Decide the equivalent non-gesture control: visible buttons with clear labels, or a menu. The gesture and the control must produce identical state changes.

### 2. Implement both paths

- Add the visible alternative: prev/next buttons (real `<button>`, labeled, focusable) that move the strip/perform the action; a scroll position or index is the shared state both paths mutate.
- The keyboard path: the strip (if it scrolls) is a focusable region per `keyboard-scrollable-regions`, and the buttons are Tab-reachable with Enter/Space operation. No path may depend on `mousemove`/`touchmove` listeners alone.
- Single-pointer support: gestures must work with any single pointer (a one-finger swipe), not only multi-finger or stylus-hover tricks; drag handles need a click-move-click alternative where the platform lacks drag.
- Never rely on `title` text or hover to explain the hidden gesture — the alternative must be discoverable by sight, keyboard, and screen reader.

### 3. Verify the result

Run the reference fixture's Playwright script. It measures: dragging the strip with a mouse moves `scrollLeft`; the visible next/prev buttons move it to the same positions; Enter on the focused next button works; the buttons are reachable and labeled; and the swipe-only baseline fails the button and keyboard assertions. Report any path not exercised.

## Examples

```text
User request: "Our product carousel can only be swiped. Desktop users without a trackpad and keyboard users can't browse it."
Inputs: the carousel strip; prev/next button labels; Playwright 1.x with a local Chromium.
Expected result: dragging moves the strip AND the buttons and keyboard reach the same positions; all fixture assertions pass.
```

The runnable fixture, the swipe-only baseline, and the exact commands are in [verify-gesture-alternatives.md](references/verify-gesture-alternatives.md).

## Limitations

- Covers a horizontal strip with drag + button alternatives. Sortable drag-and-drop with keyboard reorder, pinch-zoom alternatives, drawing surfaces, and long-press menus need the same principle applied per interaction and are not exercised.
- The fixture drives the swipe as a horizontal wheel event (what a trackpad swipe produces); real touch-drag physics, multi-finger gestures, and mouse drag-to-scroll are not simulated.
- The fixture measures position state and control operability — not screen-reader announcements or the visual affordance quality of the buttons.
- Passing the fixture does not certify every gesture on the page; only the measured interaction is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- WCAG 2.2: [2.5.1 Pointer Gestures](https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures.html), [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)
- MDN: [Touch events](https://developer.mozilla.org/en-US/docs/Web/API/Touch_events), [Drag and drop](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)
- Related skills: `keyboard-scrollable-regions` (pending), `better-accessibility`, `hover-independent-actions` (pending), `slideshow`

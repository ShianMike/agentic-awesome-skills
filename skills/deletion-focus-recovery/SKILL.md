---
name: deletion-focus-recovery
description: "Move focus to a defined target when the focused list item is deleted, and announce the new count. Use when keyboard users lose their place after deleting a row or card."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [keyboard, focus, lists, accessibility, interaction, frontend]
---

# Deletion focus recovery

## Overview

Removing a DOM node that contains the focused element silently drops focus to `<body>`, so a keyboard user mid-list loses their place and must Tab from the page top. This skill defines the recovery target before deleting — the next item's action, else the previous item's action, else a focusable heading/empty state — moves focus there in the same handler, and announces the new item count from a polite live region. A runnable browser fixture drives deletions with Enter and measures where focus lands after each removal, including the last item, and demonstrates the naive removal that strands focus on `<body>`.

## When to Use

- A list, table, or card grid has per-row delete/remove/close buttons, and keyboard users report "losing their spot" or having to Tab through the whole page after a delete.
- A review reports focus landing on `<body>` after a dynamic removal.
- Use this skill for focus recovery around removals. Toast/live-region wording rules live in `better-accessibility` (screen readers) and `ux-copy`; drag-to-reorder is out of scope; error handling for failed deletes belongs to the application. For focus behavior when opening dialogs see `better-accessibility`'s dialog guidance.

## Prerequisites

- The list markup with one interactive action per row (or the row itself interactive), and the polite count region.
- A browser automation runner such as Playwright to drive keyboard activation and read `document.activeElement`. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Identify the row's focusable element (its action button), the container, and what should receive focus when the row disappears. Decide the empty case's target: a heading with `tabindex="-1"` above the list, or the empty state's primary action (see `useful-empty-states`, pending contributor skill).

### 2. Implement the recovery

- In the delete handler, compute the target **before** removing the row: the next row's action button, else the previous row's action button, else the pre-designated fallback target when the list empties.
- Remove the row, then call `.focus()` on that target in the same handler. Never leave the removal to a re-render that finishes after focus would have been placed.
- Keep the target's browser focus ring; do not `outline: none` it.
- Update a visually hidden `role="status"` region with the new count ("3 items") so the removal is heard, not just seen. Do not use `role="alert"` for routine deletions.
- If deletion is asynchronous or reversible (undo), keep focus on the surviving target and put the undo action in the announced region — never leave focus on the removed node's promise.

### 3. Verify the result

Run the reference fixture's Playwright script. It presses Enter on row delete buttons and checks the exact focused target after each deletion (the next row's Delete, the previous row's Delete, then the heading). It also checks the new count and `role="status"` after each deletion and verifies that each focus target has a nonzero computed outline. Report any case the script leaves untested.

## Examples

```text
User request: "Keyboard users deleting rows in our file list end up back at the page top. Fix it."
Inputs: the list with per-row Delete buttons; fallback heading; Playwright 1.x with a local Chromium.
Expected result: deleting the focused row moves focus to the next row's Delete (or the previous row's, or the heading when emptied), the count announcement updates, and focus never lands on body; all fixture assertions pass.
```

The runnable fixture, the naive baseline, and the exact commands are in [verify-deletion-focus.md](references/verify-deletion-focus.md).

## Limitations

- Covers a flat list of removable rows. Nested trees, paginated tables, and virtualized windows need the same rule applied to their own next/previous concept and are not exercised.
- The fixture measures focus destination and announcements' wiring, not real screen-reader output; `aria-live` politeness timing across browsers is not asserted.
- Undo flows, server-side failures, and optimistic deletion need their own focus checks. The fixture measures focus after each synchronous deletion handler finishes.
- Passing the fixture does not certify every removal path; only the measured sequence is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- WAI-ARIA Authoring Practices Guide: [Focus management concepts](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/)
- MDN: [`HTMLElement.focus()`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus), [`aria-live`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-live)
- Related skills: `better-accessibility`, `useful-empty-states` (pending), `responsive-data-tables` (pending), `form-error-summary` (pending)

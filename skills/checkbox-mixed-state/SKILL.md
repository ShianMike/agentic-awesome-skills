---
name: checkbox-mixed-state
description: "Build a select-all checkbox that shows mixed state, toggles all children, and exposes real keyboard states. Use for list toolbars and permission pickers."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [checkbox, forms, accessibility, keyboard, interaction, frontend]
---

# Checkbox mixed state (select all)

## Overview

A "select all" checkbox has three states: unchecked, mixed (some children checked), and checked (all children). The mixed state is not a style — it is `aria-checked="mixed"` on a real `<input type="checkbox">` with the browser's own indeterminate rendering, updated whenever any child changes, and Space toggles all children from either mixed or unchecked. Custom `div` checkboxes with only a CSS class can't express any of this: screen readers hear a plain click target with no state, and keyboard users get nothing. A runnable browser fixture drives a child checkbox and the select-all box with keyboard and mouse, measuring state transitions, keyboard operability, and the announced state at every step — against a custom baseline with no states at all.

## When to Use

- A list toolbar, permissions picker, or filter panel offers "select all" over child checkboxes.
- A review reports the select-all box "doesn't show half-selected" or is invisible to assistive tech.
- Use this skill for the select-all pattern. Single checkboxes with labels belong to `better-accessibility` (forms); tree views and listbox selection are different widgets; radio groups (exactly one choice) are not checkboxes and must not use `aria-checked="mixed"`.

## Prerequisites

- The child checkboxes' markup and a container to observe them; knowledge of the checked state source (DOM or framework state).
- A browser automation runner such as Playwright to drive keyboard input and read `checked`/`indeterminate`/`aria-checked`. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

List the child checkboxes and the select-all control. Confirm the children are real `<input type="checkbox">` elements with labels, and decide what "all" means when new children appear dynamically.

### 2. Implement the three states

- Keep the select-all control a real `<input type="checkbox">` with a `<label>`. Set its `indeterminate` property (and `aria-checked` accordingly) whenever any child changes: none checked → unchecked; some → `indeterminate` + `aria-checked="mixed"`; all → checked.
- Space on the select-all box checks all children when unchecked or mixed, and unchecks all when checked. Do not re-implement Space yourself for the box — only sync the children in its `change` handler.
- Never build the checkbox from a `div` with a click handler: it loses focusability, Space/Enter operation, form semantics, and the state announcement. If it must be custom, it needs the full ARIA checkbox pattern (`role="checkbox"`, `tabindex="0"`, Space handler, `aria-checked` cycling) — but native plus `indeterminate` is simpler and free.
- Announce nothing extra per click: the input's own state change is the announcement. Bulk-count toasts are a separate concern.

### 3. Verify the result

Run the reference fixture's Playwright script. It checks one child, then all children, and measures: the select-all box reports unchecked → mixed → checked (via `indeterminate`, `aria-checked`, and visual state); Space on the select-all box checks all children; Space again unchecks them; the children themselves are keyboard-operable; and the select-all control is a real focusable input. Report any path not exercised.

## Examples

```text
User request: "Our 'select all' checkbox can't show the half-selected state and VoiceOver users can't tell what it does."
Inputs: the child checkbox list and select-all control; Playwright 1.x with a local Chromium.
Expected result: the box reports unchecked/mixed/checked as children change, Space toggles all children, and all controls are real inputs; all fixture assertions pass.
```

The runnable fixture, the stateless baseline, and the exact commands are in [verify-mixed-state.md](references/verify-mixed-state.md).

## Limitations

- Covers one flat group of children under one select-all control. Nested groups (select-all per section) apply the rule recursively but are not exercised; trees and listboxes are different widgets.
- The fixture measures `checked`/`indeterminate`/`aria-checked` and keyboard operation, not real screen-reader announcements of "mixed", which vary by engine.
- Frameworks that re-render inputs on state change must keep the input identity stable for focus; the fixture uses plain DOM.
- Passing the fixture does not certify the whole form; only the select-all pattern is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- WAI-ARIA Authoring Practices Guide: [Checkbox pattern (mixed state)](https://www.w3.org/WAI/ARIA/apg/patterns/checkbox/)
- MDN: [`<input type="checkbox">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/checkbox), [`HTMLInputElement.indeterminate`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/indeterminate)
- Related skills: `better-accessibility`, `hover-independent-actions` (pending), `form-error-summary` (pending)

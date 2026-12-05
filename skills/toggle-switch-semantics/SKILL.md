---
name: toggle-switch-semantics
description: "Build on/off setting switches as native checkboxes with switch styling, aria-checked state, and labels that do not rely on position. Use for settings toggles without a component library."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [switch, forms, accessibility, keyboard, css, frontend]
---

# Toggle switch semantics

## Overview

A settings switch is a checkbox in a costume: the reliable implementation styles a real `<input type="checkbox">` as a switch (no custom ARIA needed), keeps its visible label beside it, announces its state with `aria-checked`, and works with Space, click, and label clicks for free. The naive version — a styled `div` toggled by a click handler — is not focusable, not keyboard-operable, and invisible to assistive tech. A runnable fixture drives a settings switch with click, keyboard Space, and label click, measuring checked state, focusability, Space operation, and label association — against a custom `div` baseline with none of it.

## When to Use

- A settings page needs on/off toggles (dark mode, notifications, defaults) and no component library is in play.
- An audit reports switches unreachable by keyboard or announced as nothing.
- Use this skill for binary instant-applied toggles. Checkboxes in a form the user submits belong to `better-accessibility`'s form rules; tri-state select-all belongs to `checkbox-mixed-state` (pending contributor skill); the full ARIA `role="switch"` custom pattern is documented only as the fallback — native wins.

## Prerequisites

- The setting's label text and its initial state; knowledge of what the toggle does on change (instant-apply vs. saved-on-submit — only instant-apply toggles look like switches).
- A browser automation runner such as Playwright to click, press Space, and read state. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Write the label as a sentence fragment the switch completes ("Notifications", "Dark theme") — never "On/Off" as the label, because the state already says on/off. Confirm the change applies immediately (a switch that submits on "Save" is a checkbox).

### 2. Implement the switch

- Markup: `<input type="checkbox" role="switch" id="…" class="switch">` wrapped in or paired with a `<label>`. Keeping the native checkbox and adding `role="switch"` announces the switch role while retaining native keyboard and form semantics; `aria-checked` (not `checked`) reflects the state to assistive tech in the switch role.
- Style the track and thumb from the input's `:checked` state (a sibling label or pseudo-element paints the track; the input itself can be visually reduced to the track). Never remove the input from the DOM or cover it so clicks miss.
- Make both states visually obvious without relying on side-of-track position alone: color plus position plus a state word or icon where the design allows.
- The change handler reads the checkbox's `checked` and applies the setting; keep the DOM state the single source of truth (no shadow `data-on` attribute that can drift).

### 3. Verify the result

Run the reference fixture's Playwright script. It measures: the switch is a real focusable input with `role="switch"`; clicking it flips `checked` and `aria-checked`; Space on the focused switch flips it; clicking the visible label flips it (label association); and the naive baseline fails all of it. Report any path not exercised.

## Examples

```text
User request: "Our settings page has custom toggle switches and keyboard users can't operate them."
Inputs: the setting markup and label text; Playwright 1.x with a local Chromium.
Expected result: the switch is a focusable checkbox with role=switch, Space and click flip checked/aria-checked together, and the label click works; all fixture assertions pass.
```

The runnable fixture, the div-toggle baseline, and the exact commands are in [verify-switch.md](references/verify-switch.md).

## Limitations

- Covers binary on/off instant-apply switches. Tri-state, grouped, or disabled-with-reason switches need additions this skill does not cover.
- The fixture measures semantics and operation, not the visual quality of the track/thumb design or real screen-reader phrasing (which differs between switch and checkbox announcements per engine).
- `role="switch"` on a native checkbox is the pragmatic pattern; projects strict about "no ARIA on native elements" can omit the role and still pass everything but the role assertion — state the choice.
- Passing the fixture does not certify the whole settings page; only the measured switch is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- WAI-ARIA Authoring Practices Guide: [Switch pattern](https://www.w3.org/WAI/ARIA/apg/patterns/switch/)
- MDN: [`role="switch"`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/switch_role), [`<input type="checkbox">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/checkbox)
- Related skills: `checkbox-mixed-state` (pending), `theme-token-switching` (pending), `better-accessibility`, `shadcn`

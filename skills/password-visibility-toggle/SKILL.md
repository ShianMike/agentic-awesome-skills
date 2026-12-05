---
name: password-visibility-toggle
description: "Add a password show/hide toggle that keeps focus and selection, updates its label, exposes state, and never clears the field. Use for signup, login, and change-password forms."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [forms, password, keyboard, accessibility, interaction, frontend]
---

# Password visibility toggle

## Overview

A "show password" control must behave like part of the field: toggling keeps focus and the caret where they are, never clears or re-enters the value, announces its state (`aria-pressed`), changes its accessible label so screen readers hear "hide password" when shown, and stays inside the field's hit area. Naive toggles that swap the input for a new element (or rebuild it in a framework) drop focus to the page start, lose the typed value, and leave the button saying "show" while the text is visible. A runnable browser fixture types a password, toggles with the keyboard and mouse, and measures value, focus, selection, state, and label at each step, demonstrating a baseline that destroys focus and selection.

## When to Use

- Any form has a password or passphrase field and the design includes (or a review requests) a show/hide control.
- A QA bug reports the password field losing focus or clearing when "show" is clicked.
- Use this skill for the toggle's interaction behavior. Password policy, strength meters, and reset flows are separate concerns; `better-accessibility` owns field labeling and autocomplete tokens (`current-password`/`new-password`); `frontend-security-coder` owns the security properties of password handling, not this interaction.

## Prerequisites

- The password field markup with its label and `autocomplete` token, and the toggle control.
- A browser automation runner such as Playwright that can drive typing, clicking, and read `document.activeElement` and selection ranges. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Confirm the field's `type="password"`, its `autocomplete` token, and the intended copy: "Show password" / "Hide password". Decide where the button sits (inside the field box, `type="button"`).

### 2. Implement the state-preserving toggle

- Use one `<button type="button">` with `aria-pressed` reflecting the shown state, and a visible label that changes with it (or an icon plus an `aria-label` swap). Do not rely on a `title` attribute alone.
- Toggle by flipping the input's `type` between `password` and `text` in place. Never remove and re-create the input element: that is what destroys focus, caret position, and selection.
- Keep the user's typed value and selection untouched; if the caret was mid-string, it should stay there after toggling. Focus stays wherever it was — on the button when the button was clicked, in the field when the shortcut is used.
- Do not auto-hide after a timeout (it yanks content the user is reading) and do not toggle on hover alone; show/hide is a deliberate action.

### 3. Verify the result

Run the reference fixture's Playwright script. It types a password, positions the caret mid-string, toggles with a click on the button and with keyboard Enter, and measures at each step: the input value survives, the input's `type` flips correctly, the button's `aria-pressed` and label update, focus stays on the button after clicking it, and the caret position is preserved after toggling from within the field. Report any path not measured.

## Examples

```text
User request: "Our 'show password' button clears the field and jumps focus to the page top. Users think the site ate their password."
Inputs: the password field and toggle button; Playwright 1.x with a local Chromium.
Expected result: toggling by click and by keyboard keeps the value, caret, and focus in place, flips type, and updates aria-pressed and the label; all fixture assertions pass.
```

The runnable fixture, the destructive baseline, and the exact commands are in [verify-password-toggle.md](references/verify-password-toggle.md).

## Limitations

- Covers a single show/hide toggle on a standard password input. Frameworks that rebuild inputs on state change need the same rule applied to their re-render path, which the fixture does not exercise.
- The fixture measures DOM behavior, not security posture (shoulder-surfing risk of visible passwords is a design decision) and not real screen-reader output.
- Autocomplete/password-manager interactions with `type` changes are not exercised; some managers re-prompt when a field's type changes.
- Passing the fixture does not certify the whole auth flow; only the toggle behaviors listed are established.

## Safety and side effects

The workflow edits project form code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture with a fake password: no network, no accounts, no real credentials, no submissions. Do not commit generated `.tmp/` outputs, and never record real passwords in fixtures or logs.

## Sources and related skills

- GOV.UK Design System: [Password input show/hide](https://design-system.service.gov.uk/components/password-input/) guidance
- MDN: [`<input type="password">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/password), [`aria-pressed`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-pressed)
- Related skills: `better-accessibility`, `form-error-summary` (pending contributor skill), `frontend-security-coder`, `localized-date-entry` (pending)

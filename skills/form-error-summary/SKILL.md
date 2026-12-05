---
name: form-error-summary
description: "Recover from failed form submits with a focusable error summary that links to each invalid field, keeps typed values, and marks failures. Use when validation errors leave users lost."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [forms, validation, error-recovery, accessibility, keyboard, frontend]
---

# Form error summary for understandable recovery

## Overview

When a submit fails validation, show one focusable error summary at the top of the form listing every failed field as a link that jumps focus to that field, keep everything the user typed, mark the failed inputs with `aria-invalid` and inline messages via `aria-describedby`, and move focus to the summary itself so the recovery path is announced first. A runnable browser fixture drives a failed submit with the keyboard and checks the summary, its links, focus behavior, inline wiring, and value preservation. The generic-error baseline provides no focus or links to help users find the errors.

## When to Use

- A multi-field form rejects submits and users cannot tell which field failed or why; a review reports "I fixed one thing, submitted, and hit a different wall each time".
- The form currently uses a generic message (an alert box or a banner) with no per-field path back.
- Use this skill for the validation-recovery presentation of already-validated input. Field labeling, autocomplete, and inline error copy guidance live in `better-accessibility` (forms) and `better-writing`; server-side validation contracts belong to `frontend-data-contracts`; date-field parsing is covered by `localized-date-entry`.

## Prerequisites

- The form markup, the validation rules that run at submit time, and the per-field error copy.
- A browser automation runner such as Playwright that can drive keyboard focus and read focus state. No network, accounts, or external services; fixtures are synthetic and validate client-side only.

## How It Works

### 1. Establish the inputs

Identify the fields, their validation rules, and the exact error message for each failure mode. Decide the summary's heading text and where the summary mounts (directly above the form, so it is found before re-reading fields).

### 2. Implement the recovery pattern

- On failed submit, render a summary container with a heading ("There is a problem") and one link per failed field. Each link's `href` points at the field's `id`; clicking (or Enter on) the link moves focus to the field — give the field `tabindex="-1"` for programmatic focus or focus the input directly in the handler.
- Move focus to the summary container (`tabindex="-1"`) immediately after the failed submit, so screen readers announce the problem list before anything else.
- Mark each failed input `aria-invalid="true"` and add its inline error ID to the existing space-separated `aria-describedby` IDs. On every submit, clear each passing field's invalid flag and inline error and remove only its error ID, even if other fields still fail. Keep any existing hints linked.
- Never clear or reset the form on failure: the user's typed values survive every failed submit. Validate after submit, not on every keystroke.
- Re-validate on the next submit and rebuild the summary from scratch so fixed fields disappear from it.

### 3. Verify the result

Run the reference fixture's Playwright script. It checks that a failed keyboard submit focuses the summary, each link focuses its own field with an associated inline error, and typed values survive. Correct one field and check that its error clears while its hint and the other field's error remain. Then correct the remaining field and check that the summary clears. Report any behavior the script leaves untested.

## Examples

```text
User request: "Users submit our signup form, see 'Invalid form', and have no idea which field is wrong. Some give up."
Inputs: the signup form with email and password rules; per-field error copy; Playwright 1.x with a local Chromium.
Expected result: a failed submit focuses an error summary linking to each bad field, activation moves focus to the field, typed values survive, and a corrected submit clears the summary; all fixture assertions pass.
```

The runnable fixture, the generic-error baseline, and the exact commands are in [verify-error-summary.md](references/verify-error-summary.md).

## Limitations

- Covers client-side validation presentation at submit time. Server-side validation, async field validation, multi-step wizards, and file inputs need the same pattern applied per step and are not exercised.
- The fixture asserts structure, focus, and value preservation; it does not measure real screen-reader output, error copy quality, or whether the rules themselves are correct.
- Cross-field validation ("password confirmation must match") is demonstrated in principle by the pattern but not asserted by the fixture.
- Passing the fixture does not certify the form's validation logic; only the recovery presentation is established.

## Safety and side effects

The workflow edits project form code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture with no network: no data is submitted anywhere, no accounts are touched, and no real service receives the form. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- GOV.UK Design System: [Error summary](https://design-system.service.gov.uk/components/error-summary/) component and behavior
- WCAG 2.2: [3.3.1 Error Identification](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html), [3.3.3 Error Suggestion](https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html)
- MDN: [`aria-invalid`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-invalid), [`aria-describedby`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-describedby)
- Related skills: `better-accessibility`, `better-writing`, `frontend-data-contracts`, `localized-date-entry`

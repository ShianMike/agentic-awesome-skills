---
name: destructive-action-confirmation
description: "Guard destructive actions with a confirmation dialog that names the target, requires a deliberate choice, and preserves focus. Use when delete or reset buttons risk irreversible damage."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [confirmation, destructive, dialogs, safety, accessibility, frontend]
---

# Destructive action confirmation

## Overview

A destructive action (delete, reset, disconnect) needs one deliberate confirmation step: a dialog that names the exact target and consequence, a destructive button labeled with the verb ("Delete project"), a safe default (focus starts on Cancel, Enter confirms Cancel), Escape cancels, and focus returns to the trigger when dismissed. The naive pattern — `window.confirm()` or worse, no confirmation — gives no styling control, no context, and inconsistent focus behavior. A runnable fixture drives the dialog with keyboard and mouse, measuring: the dialog names the target, focus starts on Cancel, Enter cancels, Escape cancels with focus back on the trigger, and the destructive path only runs after the explicit confirm — against a `window.confirm` baseline whose behavior the fixture shows to be outside the page's control.

## When to Use

- An action destroys data or state that cannot be trivially recovered (delete, disconnect, reset, overwrite).
- A review reports accidental data loss from a mis-clicked destructive button.
- Use this skill for the confirmation step. Undo-based flows are the superior alternative when available (confirmations are friction; undo is safety); dialog focus-trap mechanics belong to `better-accessibility`'s dialog guidance; bulk-delete confirmation copy belongs to `ux-copy`.

## Prerequisites

- The destructive action's trigger, the target's name for the dialog copy, and what "destructive" means here (irreversible? recoverable for N days?).
- A browser automation runner such as Playwright to drive the dialog by keyboard and mouse. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Capture the target name to display ("Delete roadmap-q3?"), the consequence in one sentence, and the button labels: destructive verb for the confirm ("Delete project"), a plain "Cancel". Never "OK"/"Yes" for destructive confirms.

### 2. Implement the confirmation

- Open a small dialog (native `<dialog>` with `showModal()` is the simplest correct mechanism: Escape handling and background inertness come free) with: title naming the action and target, one consequence sentence, Cancel and the destructive button.
- Focus starts on Cancel — the safe choice is the default; Enter on open must not destroy anything.
- Escape (and the dialog's dismiss affordances) cancel without side effects; on any dismissal, focus returns to the trigger.
- The destructive button carries the verb and a distinct destructive style; the action runs only in the confirm handler. Nothing irreversible runs on hover, focus, or dialog open.
- Do not stack confirmations (confirm the delete, then ask "are you sure" again) and do not confirm recoverable actions — friction without safety trains users to click through.

### 3. Verify the result

Run the reference fixture's Playwright script. It opens the dialog and measures: the title names the target; initial focus is on Cancel; Enter cancels without running the action; Escape cancels with focus back on the trigger; clicking the destructive button runs the action exactly once. Report any path not exercised.

## Examples

```text
User request: "Admins keep deleting the wrong project from the list. Add a confirmation that actually stops mis-clicks."
Inputs: the delete trigger and target names; Playwright 1.x with a local Chromium.
Expected result: the dialog names the target, Enter/Escape cancel safely with focus returned, and only the explicit Delete click runs the removal; all fixture assertions pass.
```

The runnable fixture, the window.confirm baseline, and the exact commands are in [verify-destructive-confirm.md](references/verify-destructive-confirm.md).

## Limitations

- Covers a single-target confirmation dialog. Multi-select bulk confirmation, typed confirmation ("type DELETE to confirm"), undo windows, and server-side soft-deletes are separate mechanisms.
- The fixture's action is a DOM removal on a synthetic list; real irreversibility (network deletes, payments) cannot be tested here and must be gated server-side as well.
- The fixture measures dialog copy, focus defaults, cancellation paths, and action counts — not real screen-reader output of native `<dialog>` (engine-dependent) or the destructive styling's aesthetics.
- Passing the fixture does not certify the application's safety; only the confirmation step's measured behavior is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture and deletes only synthetic list items: no network, no accounts, no real data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- NN/g: [Confirmation dialogs](https://www.nngroup.com/articles/confirmation-dialog/) guidance
- MDN: [`<dialog>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog), [`showModal()`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/showModal)
- WAI-ARIA Authoring Practices Guide: [Dialog (modal) pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)
- Related skills: `better-accessibility`, `form-error-summary` (pending), `deletion-focus-recovery` (pending), `ux-copy`

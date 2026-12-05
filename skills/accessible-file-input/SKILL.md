---
name: accessible-file-input
description: "Keep file uploads on a real input type=file: label-associated, picker opened by keyboard and label click, chosen file named. Use when custom upload divs strand keyboard users."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [forms, file-upload, keyboard, accessibility, frontend]
---

# Accessible file input

## Overview

A file upload built on a styled `div` loses everything the native `<input type="file">` provides: keyboard activation, the picker, the announced value, and drag-drop wiring. The accessible version keeps the real input in the DOM (visually integrated with `::file-selector-button` styling or a label-wrapped custom button), associates a human label with it, restricts types with `accept`, and names the chosen file visibly after selection. A runnable fixture proves the native paths: keyboard Enter opens the picker (observed via the browser's file-chooser event), the label click opens it, `setInputFiles` selection shows the filename, and the custom-div baseline provides none of it.

## When to Use

- A form collects files (attachments, imports, avatars) and the design uses a custom-styled upload control.
- An audit reports the upload unreachable by keyboard or the chosen file never announced.
- Use this skill for single-file selection controls. Multi-file queues, chunked uploads, progress, and drag-drop zones are additional layers (drag-only interactions are `gesture-alternative-controls`, pending); client-side validation of file size/type before upload is a separate concern.

## Prerequisites

- The upload control's markup and intended copy ("Attach receipt"), plus the accepted types (`accept=".pdf,.png"`).
- A browser automation runner such as Playwright that can observe the file-chooser event and set files programmatically. No network, accounts, or external services; the fixture uses a synthetic text file.

## How It Works

### 1. Establish the inputs

Write the label text as the action ("Attach receipt"), list accepted extensions/MIME types, and decide where the selected file's name appears.

### 2. Implement on the native input

- Keep a real `<input type="file">` with an associated `<label>` (wrapping or `for`/`id`); style the button via `input::file-selector-button` or visually restyle the whole control while leaving it operable. The input stays in the DOM — never a click-target div that hides the real input behind `display: none` (that severs keyboard and picker access in several engines).
- Set `accept` to the real supported types; it filters the picker and sets expectations.
- On `change`, show the selected file's name (`input.files[0].name`) near the control and announce it via a `role="status"` region; empty selection clears the name. The native input announces its own value too, but a visible name survives focus loss.
- Multiple files: keep `multiple` off until the flow genuinely supports it, and list each chosen name.

### 3. Verify the result

Run the reference fixture's Playwright script. It measures: a real `input[type=file]` exists with an associated label and `accept`; pressing Enter on the focused input opens the file chooser (file-chooser event observed); clicking the label opens it; after selection the filename is displayed and announced; and the custom-div baseline fails all of it. Report any path not exercised.

## Examples

```text
User request: "Our 'Attach receipt' button is a styled div; keyboard users can't upload and support tickets prove it."
Inputs: the upload markup and accepted types; Playwright 1.x with a local Chromium.
Expected result: Enter on the focused input and a label click both open the picker, accept is set, and the selected file's name shows and is announced; all fixture assertions pass.
```

The runnable fixture, the div-upload baseline, and the exact commands are in [verify-file-input.md](references/verify-file-input.md).

## Limitations

- Covers single-file selection and display. Drag-drop zones, multi-file management, chunked/progressive uploads, and camera capture (`capture` attribute) are not exercised.
- The fixture observes the native file-chooser event rather than driving an OS dialog; real dialog behavior per platform is out of scope.
- Client-side size/type validation, virus scanning, and server errors are separate concerns this skill only mentions.
- Passing the fixture does not certify the whole upload flow; only the measured control behaviors are established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local file: no network, no uploads to anywhere, no accounts, no real user files. Do not commit generated `.tmp/` outputs, and never use real user documents in fixtures.

## Sources and related skills

- MDN: [`<input type="file">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/file), [`::file-selector-button`](https://developer.mozilla.org/en-US/docs/Web/CSS/::file-selector-button)
- WCAG 2.2: [4.1.2 Name, Role, Value](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html)
- Related skills: `better-accessibility`, `form-error-summary` (pending), `gesture-alternative-controls` (pending), `async-progress-perceivable` (pending)

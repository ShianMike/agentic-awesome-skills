---
name: otp-input-autofill
description: "Collect one-time codes in a single input with autocomplete=one-time-code: pasting works, SMS autofill works, keyboards show digits. Use when OTP boxes break paste and autofill."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [forms, otp, one-time-code, paste, autofill, accessibility, frontend]
---

# OTP input with working paste and autofill

## Overview

Six single-character boxes are the classic anti-pattern for one-time codes: pasting the code lands one digit in the first box and silently loses the rest, SMS-code autofill has no single field to target, and screen readers hear six unlabeled fragments. The reliable pattern is one input: `autocomplete="one-time-code"` so iOS and password managers offer the SMS code, `inputmode="numeric"` so mobile keyboards show digits, a `pattern`/`maxlength` matching the code length, and styling that can still look segmented (a letter-spaced single input). A runnable fixture pastes a 6-digit code and measures what each variant captures — the six-box baseline loses five digits; the single input holds the whole code.

## When to Use

- A login or verification flow asks for a one-time code (SMS, email, authenticator).
- Users report pasting codes "not working" or phones never offering the SMS code.
- Use this skill for code entry. Full two-factor flows, WebAuthn/passkeys (the superior mechanism), and rate limiting are separate concerns; `better-accessibility` lists the `one-time-code` token among autocomplete values without covering the paste/autofill failure mode.

## Prerequisites

- The code's length and alphabet (usually 6 digits), the label copy ("Enter the 6-digit code"), and how the code is delivered (SMS for `one-time-code` autofill).
- A browser automation runner such as Playwright that can paste into the input and read the captured value. No network, accounts, or real codes; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Confirm the code format (length, digits-only vs alphanumeric) and delivery channel. For SMS codes on iOS, `autocomplete="one-time-code"` enables the system suggestion above the keyboard; email/authenticator codes get no such suggestion but still benefit from the single-field shape.

### 2. Implement the single input

- One `<input>`: `type="text" inputmode="numeric" autocomplete="one-time-code" maxlength="6" pattern="[0-9]{6}"` with a real label. Do not set `type="number"` (codes with leading zeros and digit grouping make it wrong).
- Style segmentation with `letter-spacing` and a monospace font if the design shows boxes; the value stays one field, so paste, autofill, and screen readers see the whole code.
- If product insists on separate boxes, they need real paste-splitting JS, per-box labels, and arrow-key movement — all of which the single input gets for free. The segmented look is a style; the single input is the mechanism.
- Announce errors per `form-error-summary` (pending contributor skill): "Enter the 6-digit code" — never per-box messages.

### 3. Verify the result

Run the reference fixture's Playwright script. It pastes a 6-digit code and measures: the single input captures all six digits; `autocomplete="one-time-code"` and `inputmode="numeric"` are set; and the six-box baseline captures one digit and exposes no autofill token. Report any path not exercised.

## Examples

```text
User request: "Our verification form has six little boxes and pasting the SMS code only fills the first one."
Inputs: 6-digit numeric code, single field; Playwright 1.x with a local Chromium.
Expected result: pasting captures the full code in one input with the one-time-code token set; all fixture assertions pass.
```

The runnable fixture, the six-box baseline, and the exact commands are in [verify-otp-input.md](references/verify-otp-input.md).

## Limitations

- Covers entry of a 6-digit code by paste and typing; the actual iOS SMS autofill suggestion and Android's autofill framework are OS-level and cannot be exercised in a desktop browser fixture — the token's presence is asserted, its OS effect is not.
- Alphanumeric codes, variable-length codes, and resend/ expiry flows are out of scope; WebAuthn/passkeys replace this flow entirely where available.
- The fixture measures captured value and attributes — not real screen-reader announcements or the segmented styling's aesthetics.
- Passing the fixture does not certify the verification flow's security; only the input's paste and attribute behavior is established.

## Safety and side effects

The workflow edits project form code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser with a synthetic code: no network, no SMS, no real accounts, no submissions. Do not commit generated `.tmp/` outputs, and never use real one-time codes in fixtures.

## Sources and related skills

- MDN: [`autocomplete`](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/autocomplete) (`one-time-code` value), [`inputmode`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/inputmode)
- WHATWG HTML: [`autocomplete=one-time-code`](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html)
- Related skills: `better-accessibility` (autocomplete token table), `form-error-summary` (pending), `password-visibility-toggle` (pending), `localized-date-entry` (pending)

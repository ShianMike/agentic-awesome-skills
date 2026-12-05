---
name: async-progress-perceivable
description: "Report slow async work with a determinate progress element: role=progressbar, live value updates, and completion announcement. Use when spinners hide whether anything is happening."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [progress, loading, accessibility, forms, frontend]
---

# Perceivable async progress

## Overview

An indeterminate spinner answers one question ("something is happening") but not the two users actually ask: is it moving, and how long is left? When the work has countable units (uploads, imports, batch jobs), report it with a real `<progress>` element — native `role="progressbar"` semantics for free — updated with live values, a text percentage beside it, and a completion announcement from a polite live region. A runnable fixture drives a batch operation, measures the element's role and `aria-valuenow`/`aria-valuemax` as the value advances, the visible percentage text, the busy-then-done announcements, and demonstrates a spinner baseline that exposes no progress semantics at all.

## When to Use

- An operation takes long enough that users wonder whether it stalled (imports, exports, multi-file uploads) and its work has countable units.
- A review reports "users refresh because the spinner gives no feedback".
- Use this skill for determinate progress of known work. Unknown-duration waits use skeleton/spinner states (`skeleton-loading-states`, pending contributor skill); time estimates are a UX-writing add-on; server-sent events and web workers are transport choices this skill plugs into but does not implement.

## Prerequisites

- The operation's progress signal (count of completed units over total, or a fraction from the backend) and where the progress region mounts.
- A browser automation runner such as Playwright to observe values over time. No network, accounts, or external services; the fixture simulates the work with timers.

## How It Works

### 1. Establish the inputs

Identify the total unit count and the update channel (callback per unit, chunk events, or polling). Decide the wording for the in-progress ("Importing 3 of 12 records…") and completion ("Import complete: 12 records") states, and the failure wording if a unit can fail.

### 2. Implement the perceivable progress

- Use `<progress max="N" value="k">` — it carries `role="progressbar"`, `aria-valuemin/max/now` semantics natively; set `aria-label` ("Import progress") on it.
- Update `value` as units complete and keep a visible human text beside it (percentage or "3 of 12"): the bar is geometry, the text is the announcement.
- Announce transitions, not every tick: a polite live region (`role="status"`) states the start and the completion; per-unit chatter floods the announcement queue. On failure, state the count completed and the recovery action.
- Keep the progress region mounted across the operation (rebuilding it per tick restarts announcements and resets geometry); update text content in place.

### 3. Verify the result

Run the reference fixture's Playwright script. It starts a simulated batch, measures the element's role, its `aria-valuemax`/`aria-valuenow` mid-run and at completion, the visible percentage text tracking, the live region's busy and completion messages, and that the baseline spinner exposes no progress semantics. Report any assertion not measured.

## Examples

```text
User request: "Our import shows a spinner for 40 seconds and users think it crashed."
Inputs: 12-unit import with per-unit callbacks; Playwright 1.x with a local Chromium.
Expected result: a progressbar element whose value advances 0→12 with visible "n of 12" text, start and completion announced politely; all fixture assertions pass.
```

The runnable fixture, the spinner baseline, and the exact commands are in [verify-progress.md](references/verify-progress.md).

## Limitations

- Covers determinate progress with countable units. Indeterminate waits, transfer speeds, cancellation mid-run, and resumable operations are not exercised.
- The fixture simulates work with timers; real backend event streams, retries, and out-of-order completion are out of scope.
- The fixture measures roles, values, and announcement wiring — not real screen-reader politeness timing or the bar's visual design.
- Passing the fixture does not certify the operation's correctness; only the progress reporting is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture with simulated work: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`<progress>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/progress), [`role="progressbar"`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/progressbar_role), [`aria-live`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-live)
- WAI-ARIA Authoring Practices Guide: [Progress bar pattern](https://www.w3.org/WAI/ARIA/apg/patterns/progressbar/)
- Related skills: `skeleton-loading-states` (pending), `useful-empty-states` (pending), `better-accessibility`, `ux-copy`

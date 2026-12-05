---
name: localized-date-entry
description: "Add locale-aware free-text date entry: per-locale placeholder, parse, range validation, and a canonical saved value. Use when users type dates in local formats."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [forms, localization, i18n, dates, intl, validation, frontend]
---

# Localized date entry

## Overview

Let users type a date in the order and separators their locale expects — `13.02.2026` in German, `02/13/2026` in US English, `2026/2/13` in Japanese — and validate it without guessing. The page derives the expected pattern from `Intl.DateTimeFormat` for the active locale, shows it as the input's placeholder, parses typed input against that pattern with real range checks (day exists in month, month 1-12), announces rejection with an accessible error, and keeps one canonical `YYYY-MM-DD` value for storage. A naive `new Date(value)` baseline rejects valid German dates and this skill's browser fixture demonstrates the difference.

## When to Use

- A form asks for a date as typed text (date of birth, start dates on receipts) for users across locales, or the locale is unknown at build time.
- The user reports invalid-date errors from users in another region, or ambiguous dates like `03/04/2026` being read in the wrong order.
- Use this skill for the entry, parse, and validation of typed dates. Use the native calendar widget (`<input type="date">`) and its round-trip concerns when the design can present a picker; `i18n-localization` owns the broader translation and RTL workflow; `frontend-data-contracts` owns server-side field contracts.

## Prerequisites

- A form in a browser environment with `Intl.DateTimeFormat` support (all current browsers; the fixture needs no polyfill). No network access, accounts, or external services; fixtures are synthetic.
- A browser automation runner such as Playwright that can set the browser locale independently of the application's active locale.

## How It Works

### 1. Establish the inputs

Identify the input element, the locales the page must serve, and where the parsed value goes (hidden field, state, API). Decide the canonical storage format (`YYYY-MM-DD` is used here) and the error-message copy in each supported language.

### 2. Implement locale-aware entry

- Use `new Intl.DateTimeFormat(activeLocale, { year: 'numeric', month: 'numeric', day: 'numeric', calendar: 'gregory', numberingSystem: 'latn', timeZone: 'UTC' }).formatToParts(...)` for the parser, placeholder, and error example. Match date fields in the formatter's order. Strip Unicode bidirectional controls from literal parts and typed or pasted text before matching, keeping the visible separators.
- Require a positive four-digit year, validate month 1-12, and check the day against the real month length (including leap years).
- On a locale switch, parse the current draft under the old pattern before rebuilding the parser, placeholder, and error example. Reformat a valid draft for the new locale with the same date and four-digit year. Clear invalid or partial drafts for re-entry and reset the previous result and error.
- On rejection, show the error message linked with `aria-describedby`, set `aria-invalid="true"` on the input, and announce it with `role="alert"`. On success, expose the canonical `YYYY-MM-DD` value for storage.
- Do not use `new Date(value)` on user input: it falls back to US order, silently rolls over out-of-range days in some engines, and returns `Invalid Date` for otherwise valid `13.02.2026`.

### 3. Verify the result

Run the reference fixture's Playwright script with a fixed `en-US` browser locale. Check placeholders, canonical values, and accessible errors. Switch from `en-US` to `en-GB` immediately after saving an ambiguous date, then resubmit to verify the same canonical value. Switch separately after a rejected entry to check that its error clears. Check both plain typed separators and the formatter's direction marks in `ar-EG-u-ca-gregory-nu-latn`. Report the app locales and engines tested.

## Examples

```text
User request: "German users get 'Invalid Date' when typing 13.02.2026 into our date field, and 03/04/2026 is read as March 4 for everyone."
Inputs: the date form field; supported locales de-DE, en-US, ja-JP; Playwright 1.x with a local Chromium.
Expected result: each locale shows its own placeholder, saves valid dates as YYYY-MM-DD, and exposes an accessible error for dates that fail the active pattern or range checks.
```

The runnable fixture, the naive baseline, and the exact commands are in [verify-date-entry.md](references/verify-date-entry.md).

## Limitations

- Covers typed Gregorian dates with four-digit years and Latin digits (`0` through `9`). Full-width digits, non-Gregorian calendars (e.g. `ja-JP-u-ca-japanese`), two-digit years, and month names ("March 4, 2026") need a locale-specific extension of the parser.
- A newly entered date that fits two formats is interpreted in the active locale's order. For example, `03/04/2026` is March 4 in US English. Confirmation of ambiguous dates requires a separate product rule.
- The parser validates the date's structure and range; it does not check business rules such as "date of birth must be in the past" or age minimums — layer those after parsing.
- The fixture measures six app locales in headless Chromium. Check other locales, engines, screen-reader announcements, and mobile keyboards separately.
- Do not infer that passing the fixture means all locales work: only the asserted behaviors in the tested locales are established.

## Safety and side effects

The workflow edits project form code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against synthetic local fixtures: no network, no accounts, no external data, no submissions to real services. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`Intl.DateTimeFormat.prototype.formatToParts`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/formatToParts), [`<input placeholder>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#placeholder), [`aria-invalid`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-invalid)
- WHATWG HTML: [Date state of `input`](https://html.spec.whatwg.org/multipage/input.html#date-state-(type=date)) (for the canonical value contract)
- Related skills: `i18n-localization`, `frontend-data-contracts`, `fixing-accessibility`, `better-writing` (error copy)

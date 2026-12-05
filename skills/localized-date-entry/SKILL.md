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
- A browser automation runner such as Playwright that can create per-locale contexts (`browser.newContext({ locale })`) for verification.

## How It Works

### 1. Establish the inputs

Identify the input element, the locales the page must serve, and where the parsed value goes (hidden field, state, API). Decide the canonical storage format (`YYYY-MM-DD` is used here) and the error-message copy in each supported language.

### 2. Implement locale-aware entry

- Derive the pattern once from the default locale: `new Intl.DateTimeFormat(undefined, { year: 'numeric', month: 'numeric', day: 'numeric' }).formatToParts(...)`, keeping the part order and literal separators. Set the input's `placeholder` from it (`DD.MM.YYYY`, `MM/DD/YYYY`, `YYYY/MM/DD`).
- Build a per-locale parser from that same pattern: match numeric groups in the part order, then validate month 1-12 and day against the real month length (including leap years) instead of trusting `Date` coercion.
- On rejection, show the error message linked with `aria-describedby`, set `aria-invalid="true"` on the input, and announce it with `role="alert"`. On success, expose the canonical `YYYY-MM-DD` value for storage.
- Do not use `new Date(value)` on user input: it falls back to US order, silently rolls over out-of-range days in some engines, and returns `Invalid Date` for otherwise valid `13.02.2026`.

### 3. Verify the result

Run the reference fixture's Playwright script. It creates `de-DE`, `en-US`, and `ja-JP` contexts and measures: the placeholder per locale, acceptance and canonical value of each locale's valid date, rejection of out-of-range days and of the other region's ambiguous order, and the error's accessibility wiring. Report the locales and engines actually tested; do not claim untested locales.

## Examples

```text
User request: "German users get 'Invalid Date' when typing 13.02.2026 into our date field, and 03/04/2026 is read as March 4 for everyone."
Inputs: the date form field; supported locales de-DE, en-US, ja-JP; Playwright 1.x with a local Chromium.
Expected result: each locale shows its own placeholder, accepts its own valid dates as the correct canonical YYYY-MM-DD, rejects impossible dates and foreign orders with an announced error; all fixture assertions pass in every tested locale.
```

The runnable fixture, the naive baseline, and the exact commands are in [verify-date-entry.md](references/verify-date-entry.md).

## Limitations

- Covers typed dates with Gregorian calendar, four-digit years, and Western digits. Full-width digits, non-Gregorian calendars (e.g. `ja-JP-u-ca-japanese`), two-digit years, and month names ("March 4, 2026") need a locale-specific extension of the parser.
- The parser validates the date's structure and range; it does not check business rules such as "date of birth must be in the past" or age minimums — layer those after parsing.
- The fixture measures three locales in headless Chromium; other locales, engines, and real screen-reader announcements must be checked separately. A mobile on-screen keyboard layout is not measured.
- Do not infer that passing the fixture means all locales work: only the asserted behaviors in the tested locales are established.

## Safety and side effects

The workflow edits project form code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against synthetic local fixtures: no network, no accounts, no external data, no submissions to real services. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`Intl.DateTimeFormat.prototype.formatToParts`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/formatToParts), [`<input placeholder>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#placeholder), [`aria-invalid`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-invalid)
- WHATWG HTML: [Date state of `input`](https://html.spec.whatwg.org/multipage/input.html#date-state-(type=date)) (for the canonical value contract)
- Related skills: `i18n-localization`, `frontend-data-contracts`, `fixing-accessibility`, `better-writing` (error copy)

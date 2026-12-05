---
name: print-stylesheet
description: "Make pages print usefully: a print media block that hides chrome, expands links, and avoids clipped content. Use when printing produces navigation bars and broken text."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [print, css, media-queries, usability, frontend]
---

# Print stylesheet

## Overview

Users print recipes, tickets, invoices, and articles — and get navigation bars, cookie banners, sidebars, and text clipped at fixed widths. A print media block fixes it: hide interactive chrome (`nav`, buttons, banners, ads), force visible colors where the design darkens text, expand link destinations after their text (`a[href^="http"]::after { content: " (" attr(href) ")" }`), and let content flow at the paper's width instead of the screen's. A runnable fixture emulates print media and measures that the nav is hidden, external links print their URLs, background colors are dropped, and the content fits the page — against a screen-only baseline where every check fails.

## When to Use

- The page is content a user might print or save to PDF (articles, reports, tickets, receipts), and a review reports unusable print output.
- A print stylesheet exists but still prints nav bars, clipped sidebars, or black-on-dark text.
- Use this skill for print output of web content. PDF generation services and server-side rendering are different tools; WCAG print-specific success criteria are out of scope; receipts/invoices with strict layouts need per-product design beyond this generic pattern.

## Prerequisites

- The page's chrome inventory (nav, headers, footers, banners, buttons) and which content must print.
- A browser automation runner such as Playwright that can emulate `media: print` and measure computed styles. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

List what must print (the main content, its headings and images) and what must not (navigation, search, share buttons, overlays, ads, cookie banners). Identify dark surfaces that would waste ink or print invisible text.

### 2. Implement the print block

- Add a `@media print { … }` block (not a separate file, unless the project prefers one): `nav, aside, .banner, .no-print { display: none }` and give the main content `width: 100%` — screen-width constraints (`max-width: 1100px`, side grids) clip at paper width.
- Print the ink: force readable text (`color: #000 !important; background: transparent !important` on body and content), and consider `[class*="dark"]` overrides if the site themes dark.
- Expand links after their text so printed URLs are readable: `@media print { a[href^="http"]::after { content: " (" attr(href) ")"; } }`.
- Avoid page-break accidents: `h2, h3 { break-after: avoid }` and `tr, img { break-inside: avoid }` keep units together.
- Never rely on `print-color-adjust: exact` to force backgrounds users do not want; default to ink-saving and let the product opt into brand-critical color.

### 3. Verify the result

Run the reference fixture's Playwright script. It emulates print media and measures: the navigation is not displayed; the main content fills the width; external links append their URL via `::after`; the body prints with transparent background and dark text; and heading `break-after` avoids are set — then it re-measures screen media to confirm nothing regressed on screen. The screen-only baseline fails every print assertion. Report any assertion not measured.

## Examples

```text
User request: "Printing our help articles gives the sidebar, a black footer, and links you can't follow. Fix printing."
Inputs: the article page's chrome inventory; Playwright 1.x with a local Chromium.
Expected result: under print emulation the nav hides, links print their URLs, text is black on transparent, and the article fills the page width; on screen nothing changed; all fixture assertions pass.
```

The runnable fixture, the screen-only baseline, and the exact commands are in [verify-print.md](references/verify-print.md).

## Limitations

- Covers screen-content print cleanup. Page size differences (A4/Letter), headers/footers set by the browser, and images-per-page pagination are browser-controlled and not asserted.
- The fixture emulates print media via Playwright; actual printer output, margin handling, and user print dialogs are not exercised.
- Dark themes, complex CSS layers, and `print-color-adjust` nuances need product-specific decisions this skill only points at.
- Passing the fixture does not certify the printed page's aesthetics; only the measured hiding, expansion, color, and width behaviors are established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture: no network, no accounts, no external data, no print jobs sent anywhere. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [Using media queries — print](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries), [`break-inside`](https://developer.mozilla.org/en-US/docs/Web/CSS/break-inside), [`print-color-adjust`](https://developer.mozilla.org/en-US/docs/Web/CSS/print-color-adjust)
- CSS-Tricks: [Print styles](https://css-tricks.com/print-perfect/)
- Related skills: `better-layout`, `better-colors`, `better-typography`

---
name: theme-token-switching
description: "Switch light and dark themes through one token mechanism: a data-theme attribute driven by one toggle, color-scheme per theme, and browser-verified behavior. Use when dark mode follows the OS but ignores the user."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [design-tokens, theming, dark-mode, css, accessibility, frontend]
---

# Theme token switching with one mechanism

## Overview

Drive light and dark themes through a single mechanism: theme tokens defined under one `data-theme` attribute selector, an explicit `color-scheme` per theme so form controls and scrollbars follow, initialization from the OS preference once at load, and one toggle whose choice is authoritative from then on. The dual-mechanism anti-pattern — tokens defined under both `prefers-color-scheme` and a class — pins the page to the OS preference so the user cannot get light mode on a dark OS. A runnable fixture measures the rendered token, `color-scheme`, text contrast, and the toggle's authority under an emulated dark OS.

## When to Use

- A site needs a light/dark toggle that respects the OS preference on first load but obeys the user afterwards.
- A review reports dark mode "won't turn off" on a dark-configured OS, or theme styles scatter across a media query, a class, and a framework plugin.
- Use this skill for the switching mechanism and token wiring. Color contrast of specific pairs belongs to `design-token-contrast` and `better-colors` (which also lists the dual-mechanism anti-pattern without an implementation); token naming and ramps belong to `design-system` and `tailwind-design-system`; flash-of-wrong-theme prevention (blocking scripts, storage) is noted here but its timing is not measured by the fixture.

## Prerequisites

- The theme token names the design already uses (`--bg`, `--fg`, or the project's equivalents) and both themes' token values.
- Playwright 1.34 or later and a local Chromium browser for the worked fixture. It uses `locator.and()` to check the accessible name on the same button that toggles the theme. The synthetic fixture requires no network, account, or external service.

## How It Works

### 1. Establish the inputs

Collect both themes' token values and every place a theme is currently applied (media queries, classes, framework theme plugins). Decide the single mechanism: a `data-theme="light|dark"` attribute on the root element is used here because it is framework-agnostic and scriptable.

### 2. Implement the single-mechanism switch

- Define the light tokens at `:root` and the dark tokens under `[data-theme="dark"]` (or the reverse default for a dark-first product). Delete the `prefers-color-scheme` token rules: the OS preference initializes the attribute once, it does not style tokens.
- Declare `color-scheme: light` and `color-scheme: dark` on the same selectors so the browser renders form controls, scrollbars, and default widget colors per theme.
- On load, set `data-theme` from `matchMedia('(prefers-color-scheme: dark)')` once, then leave the attribute alone: the toggle changes only the attribute, and the attribute is the single source of truth.
- Keep the toggle's accessible name stable and use `aria-pressed` to express whether dark theme is active. Re-check text contrast in both themes (see `better-colors`).

### 3. Verify the result

Emulate a dark OS before loading the changed project page. Check the project's rendered dark tokens and `color-scheme: dark` on load, the light tokens and `color-scheme: light` after the first click, and the return to dark after the second. At each step, verify that the same toggle keeps its accessible button name and that `aria-pressed` reflects whether dark theme is active.

Measure contrast for the actual text and the surface behind it in each theme. Composite translucent surfaces over the layers beneath them until you reach the visible backdrop, then composite translucent text over that backdrop. For gradients and images, check the least favorable background behind the text. Record the contrast check as incomplete if you cannot establish the rendered colors. Report the project results separately from the fixture.

Run the synthetic fixture's Playwright script to check the procedure and record its outcome.

## Examples

```text
User request: "Dark mode follows my OS, but clicking the light toggle does nothing — the page stays dark."
Inputs: both themes' token values, a toggle button, and Playwright 1.34 or later with local Chromium.
Expected result: dark tokens and color-scheme: dark on first load under a dark OS; the toggle flips to light tokens and color-scheme: light; contrast passes in both; all fixture assertions pass.
```

The runnable fixture, the dual-mechanism baseline, and the exact commands are in [verify-theme-switching.md](references/verify-theme-switching.md).

## Limitations

- The fixture does not measure flash-of-wrong-theme timing (a blocking pre-paint script), persistence across reloads, or multi-user-server-side themes; those are real concerns but need separate checks.
- Covers a two-theme attribute mechanism. Three or more themes, per-component themes, framework theme plugins (e.g. Tailwind `dark:` class strategy details), and `print` media themes are not exercised.
- The fixture measures flat sRGB page backgrounds and body text. For other text and surfaces in a real design system, use `design-token-contrast`.
- Passing the fixture does not certify the site's theming everywhere; only the measured selectors and states are established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested. Review-only use is read-only. The synthetic fixture runs in a local browser and requires no network, accounts, external data, or deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`color-scheme`](https://developer.mozilla.org/en-US/docs/Web/CSS/color-scheme), [`prefers-color-scheme`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme), [CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/--*)
- web.dev: [color-scheme](https://web.dev/articles/color-scheme)
- WAI-ARIA Authoring Practices Guide: [Button pattern](https://www.w3.org/WAI/ARIA/apg/patterns/button/)
- WCAG 2.2: [Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- Related skills: `better-colors`, `design-token-contrast`, `design-system`, `tailwind-design-system`

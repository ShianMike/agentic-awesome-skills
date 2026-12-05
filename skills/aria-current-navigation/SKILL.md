---
name: aria-current-navigation
description: "Mark the current page in nav links with aria-current=\"page\" plus a non-color visual cue, so screen readers announce it and sighted users see it. Use for site and breadcrumb navigation."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [navigation, aria, accessibility, screen-readers, css, frontend]
---

# aria-current navigation

## Overview

Marking the current page with a `.active` class and a color change tells screen-reader users nothing: the link sounds identical to every other link. This skill adds `aria-current="page"` to exactly the current link (the page stays a link — do not strip its `href`), pairs it with a visual distinction that is more than color (weight, underline, or a marker), and leaves all other links unmarked. A runnable browser fixture measures the wiring: exactly one `aria-current="page"`, the marked link visually differs beyond color, the others carry no `aria-current`, and the current link keeps its `href` — against a color-only baseline that screen readers cannot perceive at all.

## When to Use

- Site navigation, breadcrumbs, or section tabs highlight the current page and the highlight is currently only a class/color.
- An audit reports "current page not announced" or a review asks for perceivable active states.
- Use this skill for marking the current location in navigation. Step indicators in wizards use `aria-current="step"` (a different token with its own pattern); `responsive-nav-disclosure` (pending contributor skill) owns the collapse behavior of nav containers; visual styling systems belong to the design skills.

## Prerequisites

- The navigation markup and knowledge of the current route/page (server-rendered or client-side).
- A browser automation runner such as Playwright to read attributes and computed styles. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Identify the nav or breadcrumb component and how the "current" page is determined (route match, section match, or explicit flag). Choose the visual treatment for the current link from the design system.

### 2. Implement the current-page marking

- Set `aria-current="page"` on exactly the link matching the current page. Exactly one per nav: two `aria-current="page"` links in one nav means a broken route match.
- Keep the link a link (`href` stays): users mid-session still reload, copy, or middle-click the current page. If the design must render the current entry as plain text, remove the anchor semantics entirely — but a disabled/self link is not an alternative to keep.
- Pair the attribute with a visual cue that survives without color vision: weight, underline, a marker icon, or a border — not a hue change alone.
- Do not add `aria-current` to non-current links, and do not use `aria-selected` or `aria-pressed` for page location — those belong to selection/pressable widgets.
- If nav is client-rendered, update `aria-current` on route change in the same render that updates the visual state, so the two can never disagree.

### 3. Verify the result

Run the reference fixture's Playwright script. It measures: exactly one link carries `aria-current="page"`; that link's computed style differs from its siblings by more than color (font weight in the fixture); no other link carries any `aria-current`; the current link retains `href`. Report any nav not measured.

## Examples

```text
User request: "Screen-reader users can't tell which section of our docs they're in — the sidebar just colors the current page."
Inputs: the sidebar nav markup and current route; Playwright 1.x with a local Chromium.
Expected result: exactly one link exposes aria-current="page", it is visually distinct beyond color, others are unmarked, and it keeps its href; all fixture assertions pass.
```

The runnable fixture, the color-only baseline, and the exact commands are in [verify-aria-current.md](references/verify-aria-current.md).

## Limitations

- Covers `aria-current="page"` in navigation. The `step`, `date`, `time`, and `location` tokens have their own patterns and are not exercised.
- Multi-level navs (section + current page) need one `aria-current` per level at most; the fixture exercises a single level.
- The fixture asserts the attribute, `href` retention, and a non-color style difference — it does not measure real screen-reader announcements or aesthetic quality.
- Client-rendered route-change updates are described but not exercised by the fixture (it loads a static page).
- Passing the fixture does not certify the site's whole navigation; only the measured nav is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`aria-current`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-current), [`<nav>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/nav)
- W3C WAI: [Menu and navigation current-page technique](https://www.w3.org/WAI/ARIA/apg/patterns/)
- WCAG 2.2: [1.4.1 Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html)
- Related skills: `responsive-nav-disclosure` (pending), `better-accessibility`, `hig-components-navigation`, `better-colors`

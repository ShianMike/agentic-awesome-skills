---
name: container-query-cards
description: "Make one card component adapt to its container, not the viewport: container-type plus @container rules, with geometry checks in a wide column and a narrow sidebar."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [responsive, container-queries, css, layout, components, frontend]
---

# Container-query cards

## Overview

Adapt a reusable card to the width of the box it sits in, not the width of the browser window: declare a container, write `@container` rules for the component's own breakpoints, and the same card stacks in a 300px sidebar while it spreads horizontally in an 800px main column on the same page. A runnable browser fixture measures both placements at one viewport width and demonstrates the viewport-media-query baseline that gets the sidebar card wrong.

## When to Use

- One card (media card, list item, product tile) is placed in regions of different widths — main column, sidebar, modal, grid with mixed column spans — and must reflow per region.
- A review reports the sidebar cards look stretched or cramped at desktop widths while the viewport is wide.
- Use this skill for component-level adaptation. Page-level layout (where regions themselves change with the viewport) still uses media queries; combine the two deliberately. `better-layout` states the preference for container queries but provides no implementation procedure or fixture; `tailwind-patterns` covers the Tailwind utility spelling. For data tables see `responsive-data-tables`.

## Prerequisites

- The card markup, its stacked and horizontal layouts, and the placement widths it must serve (the fixture uses a ~800px main column and a 300px sidebar at a 1280px viewport).
- A browser automation runner such as Playwright for the geometry checks. No network, accounts, or external services; fixtures are synthetic. Container queries require a browser released after mid-2023 (Chromium 105+, Firefox 110+, Safari 16+).

## How It Works

### 1. Establish the inputs

List every placement and its available width range (deduct the region's padding). Pick the component breakpoint where the card's content stops fitting horizontally — from the content, not device presets. Record the two extreme placements for verification (widest and narrowest).

### 2. Implement the container queries

- On the card wrapper, declare `container-type: inline-size` (and a `container-name` if several nested containers exist). This lets the card's own box act as the query target; do not put `container-type` on an element whose intrinsic size you still need (it becomes size-contained).
- Write the default (stacked) layout outside any query and the horizontal layout inside `@container (min-width: <breakpoint>)`, scoping selectors inside the query to the card's parts.
- Do not duplicate the same rule in a viewport media query; media queries remain only for page regions. Verify no ancestor sets a conflicting container name.

### 3. Verify the result

Run the reference fixture's Playwright script at a single wide viewport. It checks that the main-column card is horizontal (thumbnail beside the text), the sidebar card is stacked (text below the thumbnail), and both cards fit horizontally within their own regions. It also checks the document for horizontal overflow. A viewport-media-query implementation fails the sidebar assertion at that width by design. Report the placements actually measured.

## Examples

```text
User request: "Our article cards look great in the feed but awful squeezed into the right sidebar on desktop — the thumbnail is a sliver."
Inputs: the card markup, placements at ~800px and ~300px, breakpoint 400px; Playwright 1.x with a local Chromium.
Expected result: at a 1280px viewport the main-column card lays out horizontally and the sidebar card stacks, with no overflow; all fixture assertions pass.
```

The runnable fixture, the viewport-media-query baseline, and the exact commands are in [verify-container-cards.md](references/verify-container-cards.md).

## Limitations

- Covers `inline-size` container queries on a single card type. Named containers, style containers, scroll containers, and nested container units (`cqw`) are not exercised.
- The card must be the container; if a shared wrapper already declares `container-type`, its width becomes the query target and the component may not adapt as intended.
- The fixture tests two placements at one viewport width in headless Chromium; real CMS-driven widths, WebKit and Firefox, and zoom/reflow at 200% are not measured.
- Passing the fixture does not certify every placement; only the measured regions are established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against synthetic local fixtures: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [CSS container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries), [`container-type`](https://developer.mozilla.org/en-US/docs/Web/CSS/container-type), [`@container`](https://developer.mozilla.org/en-US/docs/Web/CSS/@container)
- web.dev: [Container queries](https://web.dev/articles/container-query)
- Related skills: `better-layout`, `tailwind-patterns`, `responsive-data-tables`

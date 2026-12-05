---
name: skeleton-loading-states
description: "Build skeleton loading states that reserve the loaded content's geometry so nothing shifts when data arrives. Use when a spinner or blank gap moves the page under the user."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [loading, skeleton, layout-shift, accessibility, motion, css, frontend]
---

# Skeleton loading states without layout shift

## Overview

Show skeleton placeholders that mirror the size and spacing of the incoming content so the container keeps its dimensions when the data arrives. Mark the container busy, provide a separate loading status, and respect `prefers-reduced-motion` for shimmer. A runnable browser fixture measures the container geometry in both states and demonstrates a spinner baseline that shifts the layout.

## When to Use

- A region fills with fetched data, images, or slow rendering and currently shows nothing, a centered spinner, or a blinking dot while the rest of the page jumps.
- A review reports CLS or "the button I was about to click moved" during loading.
- Use this skill for the loading state itself in any stack (the fixture is plain HTML/CSS/JS; translate to the project's components). For the wording of empty, error, or loaded-state copy use `ux-copy` or `better-writing`; for React or Angular component libraries see `react-ui-patterns` or `angular-ui-patterns`; whole-page performance budgets belong to the web-performance skills.

## Prerequisites

- The shape of the loaded content (element sizes, margins, line heights) or the ability to fix heights on it; skeletons only prevent shift if both states share geometry.
- Playwright 1.45 or later with local Chromium to control the fixture clock, measure bounding boxes, and emulate reduced motion. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Lay out the loaded content first and record the real geometry of each element (avatar diameter, title height, line heights, gaps). Decide the loading trigger (fetch, navigation, button) and where the skeleton mounts in the same container.

### 2. Implement the skeleton

- Build one skeleton shape per loaded element with the same `width`, `height`, `border-radius`, and margins as the real content. Do not use generic bars for media or fixed content heights that differ from the loaded result.
- Mark the container `aria-busy="true"` while loading. Mount an initially empty `role="status"` element outside the busy region and update it with text such as "Loading profile" after the live region is established. The shimmer is decorative.
- Animate with a subtle opacity shimmer, and disable it under `@media (prefers-reduced-motion: reduce)` with `animation: none`. Avoid full-width layout-affecting transitions.
- On arrival, replace the skeleton in one DOM update, remove `aria-busy`, and update or clear the status element. On failure, replace the skeleton with the error state in the same slot — never leave the skeleton shimmering forever.

### 3. Verify the result

Exercise the changed project with a controlled loading delay on initial load and reload. While loading, check that the skeleton replaces the spinner, the region has `aria-busy="true"`, and a `role="status"` element outside it contains the loading message. When the content arrives, check that the skeleton disappears, the region keeps its dimensions, `aria-busy` clears, and the status updates or clears. Emulate reduced motion and check that the shimmer is disabled.

Run the reference Playwright script for the synthetic skeleton and spinner fixtures. Report the engines and cases separately for the changed project and the fixture.

## Examples

```text
User request: "Our profile card shows a spinner and then the whole page jumps when the data lands. Fix it."
Inputs: the profile card markup, known content geometry, and Playwright 1.45 or later with local Chromium.
Expected result: the card keeps its height and width. It is busy during loading and clears aria-busy on completion. The separate status updates, and reduced motion disables the shimmer.
```

The runnable fixture, the spinner baseline, and the exact commands are in [verify-skeleton-loading.md](references/verify-skeleton-loading.md).

## Limitations

- Geometry parity requires known or bounded content sizes; unbounded user text that wraps differently than the skeleton will still shift by the difference — clamp it or accept the delta and measure it.
- Covers a single loading region, not streaming lists, infinite scroll, or Suspense boundaries; those apply the same parity idea per item.
- The fixture measures one card in headless Chromium; real network timing, CLS tooling (Lighthouse), and screen-reader announcements are not exercised. Reduced-motion emulation is a media query check, not a real OS setting.
- Passing the fixture does not certify the page's total CLS; only the measured region's stability is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verify the project in a local or test environment with controlled data. The standalone fixture runs locally with synthetic data. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- web.dev: [Loading performance and CLS](https://web.dev/articles/loading-performance), [Skeleton screens](https://web.dev/articles/skeleton-screens) considerations
- MDN: [`aria-busy`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-busy), [`prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion), [`role="status"`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/status_role)
- Related skills: `ux-copy`, `better-writing`, `react-ui-patterns`, `angular-ui-patterns`, `better-ui` (motion recipes)

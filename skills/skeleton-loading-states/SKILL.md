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

Show skeleton placeholders that mirror the size and spacing of the incoming content, so the container's bounding box is identical before and after the data arrives and nothing moves. The skeleton carries the loading semantics (`aria-busy`, a `role="status"` announcement), its shimmer respects `prefers-reduced-motion`, and it is removed without leaving dead DOM. A runnable browser fixture measures the container geometry in both states and demonstrates a naive spinner baseline that visibly shifts the layout.

## When to Use

- A region fills with fetched data, images, or slow rendering and currently shows nothing, a centered spinner, or a blinking dot while the rest of the page jumps.
- A review reports CLS or "the button I was about to click moved" during loading.
- Use this skill for the loading state itself in any stack (the fixture is plain HTML/CSS/JS; translate to the project's components). For the wording of empty, error, or loaded-state copy use `ux-copy` or `better-writing`; for React or Angular component libraries see `react-ui-patterns` or `angular-ui-patterns`; whole-page performance budgets belong to the web-performance skills.

## Prerequisites

- The shape of the loaded content (element sizes, margins, line heights) or the ability to fix heights on it; skeletons only prevent shift if both states share geometry.
- A browser automation runner such as Playwright that can measure bounding boxes and emulate reduced motion. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Lay out the loaded content first and record the real geometry of each element (avatar diameter, title height, line heights, gaps). Decide the loading trigger (fetch, navigation, button) and where the skeleton mounts in the same container.

### 2. Implement the skeleton

- Build one skeleton shape per loaded element with the same `width`, `height`, `border-radius`, and margins as the real content. Do not use generic bars for media or fixed content heights that differ from the loaded result.
- Mark the container `aria-busy="true"` while loading and include a visually hidden `role="status"` element with text like "Loading profile". The shimmer is decoration only; it must not be the loading announcement.
- Animate with a subtle opacity shimmer, and disable it under `@media (prefers-reduced-motion: reduce)` with `animation: none`. Avoid full-width layout-affecting transitions.
- On arrival, replace the skeleton in one DOM update, remove `aria-busy`, and update or clear the status element. On failure, replace the skeleton with the error state in the same slot — never leave the skeleton shimmering forever.

### 3. Verify the result

Run the reference fixture's Playwright script. It measures the container's bounding box during loading and after the swap (asserting zero height/width change), checks skeleton visibility and `aria-busy`, verifies the status announcement, and asserts the shimmer is disabled under emulated reduced motion. Report any assertion not measured and the engines actually tested.

## Examples

```text
User request: "Our profile card shows a spinner and then the whole page jumps when the data lands. Fix it."
Inputs: the profile card markup; known content geometry; Playwright 1.x with a local Chromium.
Expected result: container height and width are byte-identical between skeleton and loaded states; aria-busy and the status announcement are present during loading and removed after; shimmer stops under reduced motion; all fixture assertions pass.
```

The runnable fixture, the spinner baseline, and the exact commands are in [verify-skeleton-loading.md](references/verify-skeleton-loading.md).

## Limitations

- Geometry parity requires known or bounded content sizes; unbounded user text that wraps differently than the skeleton will still shift by the difference — clamp it or accept the delta and measure it.
- Covers a single loading region, not streaming lists, infinite scroll, or Suspense boundaries; those apply the same parity idea per item.
- The fixture measures one card in headless Chromium; real network timing, CLS tooling (Lighthouse), and screen-reader announcements are not exercised. Reduced-motion emulation is a media query check, not a real OS setting.
- Passing the fixture does not certify the page's total CLS; only the measured region's stability is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against synthetic local fixtures: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- web.dev: [Loading performance and CLS](https://web.dev/articles/loading-performance), [Skeleton screens](https://web.dev/articles/skeleton-screens) considerations
- MDN: [`aria-busy`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-busy), [`prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion), [`role="status"`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/status_role)
- Related skills: `ux-copy`, `better-writing`, `react-ui-patterns`, `angular-ui-patterns`, `better-ui` (motion recipes)

---
name: responsive-embeds
description: "Make iframe and video embeds fit any viewport: aspect-ratio boxes, max-width, no horizontal overflow. Use when a YouTube or map embed breaks the page on mobile."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [embeds, iframe, video, responsive, aspect-ratio, css, frontend]
---

# Responsive embeds

## Overview

Third-party embeds (videos, maps, docs) ship with fixed pixel widths that overflow narrow viewports and drag the whole page sideways. This skill wraps every embed in a box that is fluid by width, reserves its aspect ratio so nothing shifts when the frame loads, caps it with `max-width` on wide screens, and keeps an accessible name on the frame. A runnable browser fixture measures the embed box at 375px and 1280px — no page overflow, correct aspect ratio, stable height across the frame load — and demonstrates the naive fixed-width embed that breaks mobile.

## When to Use

- A page embeds a video, map, form, or document viewer and the frame is wider than a phone viewport, causing sideways scrolling or clipping.
- A review reports CLS when the embed finishes loading, or "the map takes over scrolling".
- Use this skill for making the embed box responsive. Keyboard traps and content inside a third-party frame are not controllable from the parent page (see Limitations); scroll hijacking by maps has its own interactive-canvas patterns; `lazy-image-loading`-style fetch concerns apply to the `loading` attribute, which this skill sets. `better-layout` owns general spacing.

## Prerequisites

- The embed URL(s) and their intrinsic aspect ratio (from the provider's code or the frame's dimensions).
- A browser automation runner such as Playwright for the geometry checks. Fixtures use a local synthetic frame — no third-party requests, accounts, or network.

## How It Works

### 1. Establish the inputs

For each embed, record its provider dimensions (e.g. 560×315 video, 16:9), and where it appears (article body, sidebar, hero). Decide the maximum width a wide-screen embed may reach.

### 2. Implement the fluid box

- Wrap the frame in a container: `width: 100%; max-width: <cap>; aspect-ratio: <w>/<h>`; the frame fills it with `width: 100%; height: 100%; border: 0`. Never keep the provider's fixed `width`/`height` attributes as the layout driver.
- The wrapper's height is then determined by its width, so no layout shift occurs when the frame content loads, and no fixed-height guess is needed.
- Set `title` on the `<iframe>` (or an accessible name on the video) describing the content, `loading="lazy"` for below-the-fold frames, and `referrerpolicy`/sandboxing per the provider's guidance.
- Do not rely on `overflow-x: auto` on a parent as the mobile fix — it hides part of the embed behind a swipe and keeps the page wider than the screen.

### 3. Verify the result

Run the reference fixture's Playwright script. At 375px it measures: the embed box fits the viewport with no page-level horizontal overflow, and the box's height follows the width at the declared ratio. At 1280px it measures the `max-width` cap and the ratio again, and it checks the container height is identical before and after the frame content loads (no shift). Report any assertion not measured.

## Examples

```text
User request: "Our blog's YouTube embed makes the whole article scroll sideways on phones."
Inputs: 16:9 video embed; cap 720px; Playwright 1.x with a local Chromium.
Expected result: at 375px the embed is 343px wide (padded), 193px tall, and the page has no horizontal overflow; at 1280px the box is capped at 720px; loading the frame does not change the box height; all fixture assertions pass.
```

The runnable fixture, the fixed-width baseline, and the exact commands are in [verify-responsive-embeds.md](references/verify-responsive-embeds.md).

## Limitations

- Covers the embed box, not the frame's internals: third-party content (map keyboard traps, autoplaying video, in-frame contrast) cannot be fixed from the parent page and is out of scope.
- Aspect ratios known at build time; providers that serve variable-ratio players can letterbox inside the fixed-ratio box.
- The fixture uses a local synthetic `about:blank`-style frame — provider-specific behavior (X-Frame-Options, consent walls, cookie prompts) and real network fetching are not exercised.
- Passing the fixture does not certify every viewport or provider; only the measured widths and the local frame are established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against synthetic local fixtures: no network, no accounts, no third-party requests, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`aspect-ratio`](https://developer.mozilla.org/en-US/docs/Web/CSS/aspect-ratio), [`<iframe>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe), [Images and media in responsive design](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding)
- Related skills: `better-layout`, `skeleton-loading-states`, `responsive-image-cropping`, `web-performance-optimization`

---
name: responsive-image-cropping
description: "Keep a hero image's subject inside the crop on every viewport: object-fit cover math, per-breakpoint object-position, and a pixel-level verification of the rendered frame."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [images, responsive, cropping, object-fit, visual-design, hero, frontend]
---

# Responsive image cropping that keeps the subject

## Overview

A full-width hero with `object-fit: cover` and a fixed height crops hard on narrow viewports, and the default center crop can push the subject — a person, a product, a marker — entirely out of frame. This skill computes the crop the browser will apply, positions the crop window with `object-position` per breakpoint so the subject stays visible, and verifies the rendered frame at both widths by scanning the actual screenshot pixels for the subject. A runnable fixture demonstrates a center-cropped baseline whose subject disappears at 375px and the corrected positioning that keeps it in frame.

## When to Use

- A hero, banner, or card image must fill a fixed-height box at every viewport width, and the important subject is not centered in the source image.
- A review says the person/product is "cut off on mobile" or "cropped weirdly on tablet".
- Use this skill for the crop geometry of a single decorative image. For choosing between image resolutions and download size use `srcset`/`sizes` (see `seo-images` or the web-performance skills); for gallery carousels see `slideshow`; for SVG illustration styling see the design skills. When the design can instead vary the box height with `aspect-ratio` so nothing is cropped, prefer that and state it.

## Prerequisites

- The source image and the pixel position of its subject (center and rough radius) — read them from the design or an image editor.
- The hero box's height per breakpoint and the crop rule (`object-fit: cover` unless the design says otherwise).
- A browser automation runner such as Playwright that can capture element screenshots for the pixel check. No network, accounts, or external services; the fixture uses a synthetic inline SVG image.

## How It Works

### 1. Establish the inputs

Record the source image's intrinsic dimensions, the subject's center and radius in source pixels, and the hero box's width and height at the narrow and wide breakpoints. Compute the `cover` scale for each breakpoint: `scale = max(boxWidth / sourceWidth, boxHeight / sourceHeight)`; the displayed size is `sourceWidth * scale` by `sourceHeight * scale`.

### 2. Position the crop window

- With `object-position: X% Y%`, the visible source region starts at `(sourceVisible - box) * X`-proportional offset; the subject stays in frame when its rendered position falls inside the box with margin for its radius. Pick the smallest per-breakpoint percentage that keeps the full subject visible; recompute at each breakpoint where the box's aspect ratio changes.
- Write the chosen positions in the CSS (media query per breakpoint), and keep `object-fit: cover` on the image with the box dimensions set on the container.
- Sanity-check the numbers: at each breakpoint, `subjectCenter * scale - offset` must sit within the box by at least the subject's rendered radius, or the subject is clipped.

### 3. Verify the result

Run the reference fixture's Playwright script. At 375px and 1280px it captures the hero element, loads the screenshot back into a canvas, and counts the subject-colored pixels in the rendered frame, requiring a visible subject at both widths and no horizontal overflow. Report the breakpoints actually measured and any assertion not run.

## Examples

```text
User request: "On phones our team hero crops everyone out of the frame — just pavement shows."
Inputs: source image 1200x600 with the subject's center at x=100, r=60; hero box 375x300 mobile, 1280x400 desktop; Playwright 1.x with a local Chromium.
Expected result: the subject's pixels are present in the rendered frame at both widths (center crop shows none at 375px); no horizontal overflow; all fixture assertions pass.
```

The runnable fixture, the center-crop baseline, and the exact commands are in [verify-image-cropping.md](references/verify-image-cropping.md).

## Limitations

- The procedure covers one subject with a known position and a solid-enough color to count in a screenshot; multi-subject compositions, gradients matching the counter color, or subjects with unknown positions need design input and manual review, not pixel counting.
- Pixel counting is a visibility check, not an aesthetic judgment — a subject can pass while awkwardly framed. Human review of the screenshots is still needed for composition quality.
- The fixture tests two widths in headless Chromium with a synthetic SVG; DPR > 1 rendering, WebKit and Firefox, `<picture>` art direction with separate crops, and `aspect-ratio`-varied boxes are not exercised.
- Passing the fixture does not certify the image at every viewport; only the measured breakpoints are established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against synthetic local fixtures: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`object-fit`](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit), [`object-position`](https://developer.mozilla.org/en-US/docs/Web/CSS/object-position), [`aspect-ratio`](https://developer.mozilla.org/en-US/docs/Web/CSS/aspect-ratio)
- web.dev: [Set the height and width of images](https://web.dev/articles/set-images-height-width) and art direction guidance
- Related skills: `seo-images`, `better-layout`, `slideshow`, `high-end-visual-design`

---
name: fluid-type-scale
description: "Set fluid viewport typography with clamp(): min/max bounds, a sloped middle, and measured sizes at real widths. Use when headings or body text jump at breakpoints or overflow phones."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [typography, fluid, clamp, responsive, css, frontend]
---

# Fluid type scale with clamp()

## Overview

Replace breakpoint-jumping font sizes with `clamp(min, preferred, max)`: a floor that keeps text readable on phones, a `rem + vw` preferred value that scales smoothly between, and a ceiling that stops poster-size text on wide monitors. The preferred value mixes a `rem` base with `vw` slope so zoom and user font-size preferences still work. A runnable browser fixture measures computed pixel sizes at five viewport widths and asserts the scale is monotonic, respects its bounds, adapts between widths, and never drops body text below 16px — and demonstrates a fixed-px baseline that never adapts at all.

## When to Use

- Headings or body copy use one size per breakpoint and either looks too small on phones or absurd on wide screens, or the design requests "fluid" typography.
- A review reports text overflow at 320px or giant headings at 2560px.
- Use this skill for the viewport-responsive type scale itself. `better-typography` owns line length, leading, `text-wrap`, and zoom behavior; design skills own the aesthetic ramp; a fixed multi-step type scale with named tokens is a valid alternative this skill is not replacing.

## Prerequisites

- The element's minimum and maximum font sizes (from the design or accessibility floor: body text ≥ 16px) and the viewport range the scale must serve (the fixture measures 320–1920px).
- A browser automation runner such as Playwright to read computed sizes at real widths. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Pick the min and max size per role from the design (e.g. body 16–18px, h1 24–40px), and the viewport span between which the type should grow. Compute the slope from the endpoints: `slope = (max − min) / (wideVW − narrowVW)`, then express the preferred value as `min − slope × narrowVW/100 rem + slope vw` so it hits the max exactly at the wide edge.

### 2. Implement the scale

- Write each size as `font-size: clamp(<min>rem, <base>rem + <slope>vw, <max>rem)`. Keep a `rem` component in the preferred value so the size keeps tracking the user's root font-size preference; a pure `vw` value ignores it.
- Floor body text at 16px minimum; do not set a smaller min even if a compact design asks.
- Let the clamp replace per-breakpoint font overrides for the same element; leftover media-query font sizes will fight the clamp inside their ranges.
- Do not clamp everything: long-form paragraphs are more stable at a fixed size; apply fluidity where the design shows the ramp (headings, hero, display text).

### 3. Verify the result

Run the reference fixture's Playwright script. It measures the computed size of each role at 320, 375, 768, 1280, and 1920px and asserts: sizes never decrease as the viewport grows, each stays within its declared min/max, the h1 actually changes size across the range, and body text never falls below 16px. Report any width not measured.

## Examples

```text
User request: "Our h1 is 32px everywhere — tiny on the marketing hero at 1920 and huge on phones. Make it fluid."
Inputs: h1 bounds 24–40px over 320–1920px; body 16–18px; Playwright 1.x with a local Chromium.
Expected result: computed h1 sizes are 24px at 320, grow monotonically to the 40px cap at 1920, body stays within 16–18px at every width; all fixture assertions pass.
```

The runnable fixture, the fixed-px baseline, and the exact commands are in [verify-fluid-type.md](references/verify-fluid-type.md).

## Limitations

- Covers viewport-fluid sizing of text; a fixed token scale, modular steps, or container-relative type (`cqw`) are alternatives not exercised here.
- The fixture asserts computed pixel sizes in headless Chromium; real user zoom, OS font scaling, and text-wrap behavior are not measured (see `better-typography`).
- Fluid type interacts with line length: a wider viewport also widens measure; pair with `max-width` on the text container, which this skill does not enforce.
- Passing the fixture does not certify the aesthetic scale, only its measured bounds and monotonicity at the tested widths.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`clamp()`](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp), [`font-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size), [Responsive design](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design)
- CSS-Tricks: [Fluid Typography](https://css-tricks.com/snippets/css/fluid-typography/)
- Related skills: `better-typography`, `better-layout`, `apple-design`

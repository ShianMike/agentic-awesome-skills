---
name: dark-mode-images
description: "Switch images per color scheme with picture and prefers-color-scheme sources, verifying the browser actually loads the right variant. Use when photos, logos, or diagrams vanish in dark mode."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [images, dark-mode, picture, responsive, css, frontend]
---

# Dark-mode images with per-scheme sources

## Overview

Images do not inherit theme tokens: a light-background diagram or a dark logo disappears on the dark surface around it. This skill serves a variant per color scheme with `<picture>` — a `<source media="(prefers-color-scheme: dark)">` plus the light `<img>` fallback — so the browser itself picks the matching asset, with no JS and a single fallback chain for non-supporting contexts. A runnable browser fixture emulates both OS color schemes and measures which source the browser actually loaded (`currentSrc`), plus that the image renders in both — against a single-asset baseline whose dark variant is never requested.

## When to Use

- Diagrams, screenshots, logos, or marketing illustrations have backgrounds tuned for one surface and become invisible (or glare) on the other.
- A review reports "the architecture diagram disappears in dark mode".
- Use this skill for per-appearance image selection. The token/theme switching mechanism is `theme-token-switching` (pending contributor skill); art direction by viewport width is `responsive-image-cropping` (pending); resolution selection (`srcset`/`sizes`) is `seo-images`; decorative background images that must not change belong to the design system.

## Prerequisites

- Both image variants (same subject, backgrounds tuned per scheme) and the means to reference them by URL.
- A browser automation runner such as Playwright that can emulate `prefers-color-scheme` and read `img.currentSrc`. No network, accounts, or external services; the fixture uses inline SVG data URIs.

## How It Works

### 1. Establish the inputs

Audit which images carry scheme-sensitive backgrounds or tones. Photos with transparent backgrounds usually need nothing; diagrams with white backgrounds and dark-stroke logos need variants. Produce both files with parallel names (`chart-light.svg`, `chart-dark.svg`).

### 2. Implement per-scheme selection

- Wrap each scheme-sensitive image in `<picture>` with `<source media="(prefers-color-scheme: dark)" srcset="chart-dark.svg">` followed by the `<img src="chart-light.svg" alt="…">` fallback. Keep the `alt` on the `img` only; `source` has no alt.
- Keep intrinsic dimensions identical between variants so the layout does not shift on scheme change; set `width`/`height` (or `aspect-ratio`) on the `img` for both.
- Do not fix dark-mode images with CSS filters alone: `filter: invert(1)` destroys photos, and hue-rotate guesses do not survive real content. Filters are a fallback of last resort, not the mechanism.
- Manual theme overrides: `<picture>` media sources respond to the OS scheme, not to a `data-theme` attribute. If the site has a manual toggle, either load both variants and swap with the token mechanism, or accept OS-following images and state the tradeoff.

### 3. Verify the result

Run the reference fixture's Playwright script. It emulates `prefers-color-scheme: light` and then `dark` and measures, per scheme: the browser-selected source (`img.currentSrc` resolves to the dark variant under dark, the light fallback under light), and that the image actually renders (nonzero `naturalWidth`). Report any scheme not tested.

## Examples

```text
User request: "Our architecture diagram is a white-background PNG and it's a black hole in the new dark theme."
Inputs: chart-light.svg and chart-dark.svg (same dimensions); Playwright 1.x with a local Chromium.
Expected result: under light the browser loads the light source, under dark the dark source, the image renders in both, and layout does not shift; all fixture assertions pass.
```

The runnable fixture, the single-asset baseline, and the exact commands are in [verify-dark-images.md](references/verify-dark-images.md).

## Limitations

- Covers OS-driven per-scheme selection with static assets. Manual theme toggles cannot re-select `<picture>` sources without a reload or JS swap (documented above); AVIF/WebP fallback chains inside each scheme are not exercised.
- The fixture measures `currentSrc` and rendering — not visual quality, contrast of the variants (use `design-token-contrast`'s method for that), or layout shift across the switch in a live theme toggle.
- Data-URI SVGs in the fixture stand in for real files; HTTP cache behavior for variant switching is not exercised.
- Passing the fixture does not certify every image; only the measured ones are established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against synthetic inline SVGs: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`<picture>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture), [`<source>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/source), [`prefers-color-scheme`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme)
- web.dev: [Dark mode images](https://web.dev/articles/remember-dark-mode-images)
- Related skills: `theme-token-switching` (pending), `responsive-image-cropping` (pending), `seo-images`, `design-token-contrast`, `better-colors`

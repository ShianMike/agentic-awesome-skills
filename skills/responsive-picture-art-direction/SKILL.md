---
name: responsive-picture-art-direction
description: Fix responsive images that select the wrong designed crop. Verify picture source order, fallback and proportions at viewport breakpoints.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [ui-design, responsive-images, art-direction, html, playwright]
---

# Responsive picture art direction

Keep the intended subject and composition at each supported width. A `picture` evaluates its source choices in order, so a broader matching condition can prevent a later, narrower crop from being selected.

## When to Use

- A hero or editorial image shows the tablet crop on narrow screens.
- The mobile focal point is cropped out even though an alternate asset exists.
- A change adds responsive crops or fallback formats and needs verification at the breakpoints.

## Prerequisites

- The actual images and the subject or content each crop should retain.
- The viewport or component breakpoints and the expected crop at each.
- An installed browser and the app's HTML source order after any framework transformations.

## 1. Map the crop rules

1. Distinguish a change of composition from a smaller copy of the same crop. Use `picture` with media sources for alternate compositions and `srcset` with the appropriate descriptors for resolution choices.
2. Write down which crop should match at each width, including the fallback. Check overlapping conditions at and immediately across their boundaries.
3. Inspect the actual `picture` sources and the browser's `img.currentSrc`. A fallback `src` alone does not identify the loaded resource.

## 2. Align source selection with the design

- Order `source` elements so the most specific intended match wins, or use non-overlapping conditions that express the same design.
- Provide a valid `img` fallback and useful alternate text for the shared subject. For the chosen format strategy, check how the browser skips unrecognized source types.
- Set intrinsic dimensions appropriate to each crop where supported and preserve the intended rendered ratio. Check the region before and after the image loads when layout movement matters.
- Keep a separate check for focal-point legibility in the real assets. A correct resource choice still needs visual review.

## 3. Verify browser results

- In fresh pages or contexts, inspect the selected resource and its decoded dimensions just below, at and above layout breakpoints.
- Check the rendered geometry and review the intended crop with realistic images.
- If the site's performance budget matters, also validate resource requests and reserved image space under the actual loading and fallback behavior.

## Example

[Select the intended crop at every breakpoint](references/verify-responsive-crop-selection.md) reproduces a broad source masking the mobile crop, then checks the resource and rendered ratio after reordering the sources.

## Limitations

- The fixture uses synthetic PNGs, one density and headless Chrome. Real asset legibility, source format support, preloading, slow loads and CSS component layouts are outside this check.
- Media query conditions evaluate the environment specified by HTML. Confirm that viewport-dependent selection fits the component's design contract.

## Safety and Side Effects

The example writes temporary synthetic images and renders an offline page. Verify links, accessibility text and rendered composition before replacing existing assets.

## Related Skills and Documentation

- [Atelier UI](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/atelier-ui/SKILL.md) for broad visual and responsive UI review.
- [HTML responsive image scenarios](https://html.spec.whatwg.org/multipage/images.html) for art direction and selection.
- [HTML picture element](https://html.spec.whatwg.org/multipage/embedded-content.html#the-picture-element) for source and fallback semantics.

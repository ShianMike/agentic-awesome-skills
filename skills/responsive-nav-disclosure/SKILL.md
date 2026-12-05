---
name: responsive-nav-disclosure
description: "Build and verify an accessible responsive navigation disclosure: button state, keyboard toggle, focus order, and breakpoint behavior. Use when a nav collapses to a toggle below a breakpoint."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [responsive, navigation, accessibility, keyboard, aria, css, frontend]
---

# Responsive navigation disclosure

## Overview

Implement a header navigation that collapses behind a toggle button below a breakpoint and expands inline above it, with behavior a keyboard or screen-reader user can verify: the button reports its state (`aria-expanded`), the collapsed panel is removed from the tab order instead of merely painted away, the toggle works from the keyboard, and the desktop layout ignores the collapsed state. The skill includes a runnable browser fixture that measures each claim instead of trusting the markup.

## When to Use

- A header nav must collapse behind a hamburger or "Menu" button on narrow viewports and show inline links on wide ones.
- A review reports that tab focus disappears into hidden nav links, or that the button state is never announced.
- Use this skill when the primary outcome is the nav's own behavior. For a whole-page accessibility audit, or unrelated controls, use `fixing-accessibility` or `better-accessibility`; for Apple-platform menu conventions use `hig-components-menus`.

## Prerequisites

- The current nav markup, the project's collapse breakpoint, and the project's styling system (plain CSS is used in the fixture; translate to the project's tokens or Tailwind utilities).
- A Chromium/WebKit/Firefox-capable browser automation runner such as Playwright for the verification step. No network access, accounts, or external data are required; the fixture is synthetic and local.
- Use a browser that supports `Element.checkVisibility()` with `opacityProperty: true` and `visibilityProperty: true` at the focus event. The later desktop check requires Intersection Observer visibility tracking (`trackVisibility` and `IntersectionObserverEntry.isVisible`). The verifier reports missing support as an incomplete check.

## How It Works

### 1. Establish the inputs

Read the existing header nav: element structure, the media query that switches layouts, and how the collapsed panel is currently hidden. If there is no breakpoint yet, choose one from the design (the fixture uses 720px) and record it.

### 2. Implement the disclosure

- Toggle with a native `<button type="button">` carrying `aria-expanded="false"` and `aria-controls` pointing at the panel's `id`. Native buttons already fire Enter and Space; do not rebuild them with `div` plus click handlers.
- Use CSS `display: none` for the collapsed panel below the breakpoint. This hides the links and removes them from the tab order.
- Update the mobile open state (the fixture uses `data-open`) and `aria-expanded` in the same button handler. Set the panel's `display` to its desktop value for both stored states. If you use the HTML `hidden` attribute for the panel, use `matchMedia` in JavaScript to set `panel.hidden = isMobile && !open` on load, on toggle clicks, and when the breakpoint changes.
- Use the same desktop breakpoint to control the toggle's visibility. If the toggle has focus when entering the desktop layout, move focus to a visible nav link before hiding the toggle.
- Keep the browser's `:focus-visible` ring on the button and the links; do not add `outline: none` without a visible replacement.

### 3. Verify the result

To use the reference Playwright script on your project, set `page.goto` to your rendered page's URL and map `.nav-toggle` to the disclosure button, `.nav-links a` to the controlled navigation links, and `#after-nav` to the next tabbable element after the nav. Match the `matchMedia` query to your breakpoint and test widths on either side. The reference uses the button's `aria-controls` panel at both widths.

For a separate desktop navigation container, keep the mobile checks on the `aria-controls` panel. In the desktop check, set `panelId` to the desktop container's ID, scope the link locator to that container's intended links, and set `expectedDesktopLinkCount` to their count. Check that the link recorded during the focus transfer belongs to that same desktop set and passes its visibility check.

In the fixture, at 375px the script checks initial `aria-expanded`, click toggle state and panel geometry, Enter/Space toggling, the computed focus outline, and that `Tab` from the collapsed toggle reaches the link after the nav. It then focuses the mobile toggle and widens to 1280px. At the focus event, check that the toggle and destination link have nonzero layout boxes and are visible according to CSS `visibility`. Check for nonzero opacity on both elements and their ancestors. After the toggle hides, check that focus stayed on the same link and that every expected desktop link is fully in view and uncovered while the stored state is collapsed. Report the assertions and browsers tested, including any screen-reader checks.

The verifier reports clipping and occlusion at the focus event as `INCOMPLETE`. Exit `0` means the automated assertions passed. Where paint at the handoff matters, establish it with an application-level visual or instrumented observation of the focus event.

## Examples

```text
User request: "Below 720px our nav becomes a hamburger. Tabbing goes through invisible links and screen readers never say whether it's open."
Inputs: existing header nav markup and breakpoint; Playwright 1.x with a local Chromium.
Expected result: collapsed panel is display:none and skipped by Tab; button exposes and updates aria-expanded; desktop width always shows the links; all fixture assertions pass.
```

The runnable fixture, a naive baseline that fails it, and the exact commands are in [verify-responsive-nav.md](references/verify-responsive-nav.md).

## Limitations

- Covers a single disclosure panel, not multi-level or flyout menus, mega-menus, or tabs; those need the APG pattern for their own widget type.
- Does not cover scroll containment, focus trapping (a nav panel is not a modal — do not trap focus in it), or sticky-header overlap; see `better-accessibility` and `better-layout` for those.
- Fixture assertions run in headless Chromium with synthetic content; VoiceOver, NVDA and TalkBack behavior is not measured by the script and must be checked separately if required.
- Do not infer that passing the fixture means the whole page is WCAG conformant; it verifies only the nav behaviors listed above.

## Safety and side effects

The workflow edits project frontend files (state change: `risk: critical`) only when implementation is requested. Review-only use is read-only. The synthetic fixture runs in a local browser and requires no network, accounts, external data, or deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- W3C: [Intersection Observer visibility algorithm](https://w3c.github.io/IntersectionObserver/#calculate-visibility-algo)

- MDN: [`aria-expanded`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-expanded), [`:focus-visible`](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible), [`<button>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button)
- WAI-ARIA Authoring Practices Guide: [Disclosure nav menu example](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation/)
- WCAG 2.2: [2.4.3 Focus Order](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html), [2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)
- Related skills: `fixing-accessibility`, `better-accessibility`, `better-layout`, `hig-components-menus`

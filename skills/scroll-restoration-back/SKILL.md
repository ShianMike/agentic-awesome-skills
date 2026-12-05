---
name: scroll-restoration-back
description: "Keep the browser Back button restoring the user's scroll position: leave history.scrollRestoration alone or restore it deliberately. Use when users lose their place after Back."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [scrolling, navigation, history, usability, frontend]
---

# Scroll restoration on Back

## Overview

Users scroll deep into a long list, follow an in-page jump or a link, press Back — and expect to land exactly where they were. The browser does this for free (`history.scrollRestoration = 'auto'`) unless the app breaks it: setting `'manual'` for a dynamic page and never restoring, or re-rendering the page from scratch on the popstate so the content that defined the position never exists. This skill keeps restoration working: leave the default alone, or take `manual` control and restore deliberately on `popstate` with the recorded position. A runnable fixture scrolls 2000px, follows an in-page jump, presses Back, and measures the restored position — against a `manual`-without-restore baseline that dumps the user at the top.

## When to Use

- A long, scrollable list or feed where users follow links and press Back, and a review reports "I lose my place every time I go back".
- An app sets `history.scrollRestoration = 'manual'` (often cargo-culted from a router setup) without a corresponding restore.
- Use this skill for scroll position across history navigation. Client-rendered infinite scroll that must re-fetch content before position makes sense is the harder variant described in Limitations; anchor-jump focus behavior is covered by `better-layout`'s scroll-padding recipes.

## Prerequisites

- The long page or list, and knowledge of any router or framework code touching the History API.
- A browser automation runner such as Playwright that can scroll, navigate, press Back, and read `scrollY`. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Search the codebase for `scrollRestoration`: any `'manual'` assignment is the suspect. Record the scrollable element (page or an inner container) and whether Back re-renders the content synchronously.

### 2. Keep (or deliberately take) restoration

- Default: do nothing. `history.scrollRestoration` is `'auto'` and the browser restores per history entry — for static or synchronously-rendered pages this is the whole fix.
- Only set `'manual'` when you will restore yourself: record `window.scrollY` (or the container's `scrollTop`) on navigation, and on `popstate`/route-change restore it after the content exists (after render, e.g. in a `requestAnimationFrame` after mount). A `manual` assignment with no restore is strictly worse than the default.
- Do not call `scrollTo` on every render — only on history-driven returns. Route changes the user initiates forward should start at the top.
- If content above the position loads asynchronously, reserve the space or restore after load, or the browser clamps to a wrong position.

### 3. Verify the result

Run the reference fixture's Playwright script. It scrolls to 2000px, follows an in-page jump link (position lost to the jump), presses Back, and measures that `scrollY` returns to approximately 2000px — and that the `manual`-without-restore baseline lands at the top. Report any path not exercised.

## Examples

```text
User request: "Reading our changelog, I scroll down, open a link, press Back, and I'm back at the top. Every time."
Inputs: the long page and any scrollRestoration assignment; Playwright 1.x with a local Chromium.
Expected result: after Back, scrollY returns to ~2000px; all fixture assertions pass.
```

The runnable fixture, the manual-without-restore baseline, and the exact commands are in [verify-scroll-restoration.md](references/verify-scroll-restoration.md).

## Limitations

- Covers page-level scroll restoration across one Back navigation. Container-scrolled panels, infinite scroll needing refetch, SPAs with async route data, and multi-step histories are described in principle but not exercised.
- The fixture measures `scrollY` after one Back; real-world timing (restoration before/after images load) depends on layout stability and is not asserted.
- Framework routers with their own scroll managers (Next.js, React Router's ScrollRestoration) already handle this; the skill applies when such a manager is absent or was disabled.
- Passing the fixture does not certify all navigation paths; only the measured Back traversal is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`history.scrollRestoration`](https://developer.mozilla.org/en-US/docs/Web/API/History/scrollRestoration), [`popstate` event](https://developer.mozilla.org/en-US/docs/Web/API/Window/popstate_event)
- HTML spec: [History and scroll restoration](https://html.spec.whatwg.org/multipage/history.html)
- Related skills: `better-layout`, `sticky-table-headers` (pending), `keyboard-scrollable-regions` (pending)

---
name: accessible-tooltips
description: "Build tooltips that appear on focus as well as hover, dismiss with Escape, and wire to the trigger with aria-describedby. Use when hover-only tooltips strand keyboard users."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [tooltips, keyboard, accessibility, hover, css, frontend]
---

# Accessible tooltips

## Overview

A tooltip must work for every input path: it shows on hover and on keyboard focus, it is associated with its trigger by `aria-describedby` so assistive tech reads it with the control, it hides on blur and mouse-leave, and Escape dismisses it while keeping focus on the trigger. The tooltip itself is never focusable and never covers the trigger. Naive hover-only tooltips (a `:hover` CSS rule or a `title` attribute) leave keyboard users with nothing. A runnable browser fixture drives focus, hover, and Escape and measures visibility, association, dismissal, and focus retention — against a hover-only baseline a keyboard user can never open.

## When to Use

- An icon, abbreviation, or truncated value needs a short explanation on demand, and the current implementation appears only for mouse users.
- A review reports tooltips unreachable by keyboard, or a `title`-only "tooltip" that touch users never see.
- Use this skill for pure tooltips (non-interactive hints). Tooltips containing focusable controls are popovers/menus — a different APG pattern; truncation affordances pair with the expand patterns in `better-layout`; the `title` attribute's limits are cataloged by `better-accessibility`. This skill extends `hover-independent-actions` (pending contributor skill), which owns reveal visibility; here the trigger-to-tip association and dismissal are the point.

## Prerequisites

- The trigger's markup and the tip text; a container strategy for the tip (inline near the trigger, positioned absolutely).
- A browser automation runner such as Playwright to drive focus, hover, and Escape. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Confirm the tip is a short static hint (one or two sentences, no links). Longer explanations belong inline or in a popover; if the tip content is essential to completing the task, show it by default instead of on demand.

### 2. Implement the tooltip

- Render the tip as a `role="tooltip"` element and reference it from the trigger with `aria-describedby="<tip-id>"`. Show it on trigger focus and hover; hide on blur and mouse-leave; on Escape, hide it and keep focus on the trigger (do not move focus into the tip).
- The tip is decoration for the trigger: it must not be a tab stop (no `tabindex`), and it should not cover the trigger or sit under sticky chrome.
- Keep the show/hide state in one place (a data attribute or class) driven by both input paths, so the two cannot disagree. Respect the reduced-motion preference for any fade animation (animation only; never delay the content's availability).
- Do not use the `title` attribute as the mechanism: it is not keyboard-reachable on many setups, not styleable, and invisible on touch. Never leave the tip as the only place critical information lives.

### 3. Verify the result

Run the reference fixture's Playwright script. It focuses the trigger and measures the tip's visibility and the `aria-describedby` association; it hovers and measures visibility; it presses Escape and measures that the tip hides while focus remains on the trigger; and it checks the tip is not in the tab order. Report any path not exercised.

## Examples

```text
User request: "Our form's field hints only appear on hover. Keyboard users never see them."
Inputs: the triggers and hint texts; Playwright 1.x with a local Chromium.
Expected result: the tip shows on focus and hover, hides on blur, Escape dismisses it with focus retained on the trigger, and it is never a tab stop; all fixture assertions pass.
```

The runnable fixture, the hover-only baseline, and the exact commands are in [verify-tooltips.md](references/verify-tooltips.md).

## Limitations

- Covers non-interactive tooltips on a single trigger. Popovers with focusable content, menus, teach-tours, and delay-tuned "intent" tooltips are not exercised.
- The fixture measures visibility, wiring, dismissal, and focus — not real screen-reader output (describedby announcement timing varies by mode) or touch long-press behavior.
- Positioning (collision with viewport edges, sticky chrome) needs per-layout work; the fixture centers a single tip and does not test edge flipping.
- Passing the fixture does not certify every tooltip; only the measured trigger is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification runs a local browser against a synthetic local fixture: no network, no accounts, no external data, no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- WAI-ARIA Authoring Practices Guide: [Tooltip pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tooltip/)
- MDN: [`aria-describedby`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-describedby), [`role="tooltip"`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/tooltip_role)
- Related skills: `hover-independent-actions` (pending), `better-accessibility`, `better-ui`, `better-writing`

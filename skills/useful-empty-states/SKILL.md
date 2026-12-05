---
name: useful-empty-states
description: "Build first-use and no-results empty states that explain the emptiness and offer one working action. Use when a list, search, or dashboard shows nothing with no way forward."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [empty-states, ux, onboarding, accessibility, forms, frontend]
---

# Useful empty states

## Overview

Replace blank panels and bare "No items." strings with an empty state that tells the user what the place is for and what to do next. In the same slot as the loaded content, show a heading that names the state, one sentence of explanation, and one primary action that works from the keyboard. A runnable browser fixture checks the visible content, named region, keyboard action, focus handoff, and polite status update after the transition.

## When to Use

- A list, search results page, table, or dashboard renders nothing on first use, after filtering, or on a fresh account.
- A review reports users staring at an empty panel with no idea what to do.
- Use this skill for the empty state's implementation and behavior. `ux-copy` and `better-writing` own the wording; React or component-library empty components are covered by `react-ui-patterns`/`shadcn`; error and loading states need different treatment (see `skeleton-loading-states` for loading, `fixing-accessibility` for form errors).

## Prerequisites

- The container that renders the loaded list (the empty state replaces it in the same slot) and the action that legitimately moves the user forward (create, clear filters, import, invite).
- A browser automation runner such as Playwright for the behavior checks. No network, accounts, or external services; fixtures are synthetic.

## How It Works

### 1. Establish the inputs

Identify why the region is empty (first use, no search results, no permission) — each cause needs different copy and a different action. Identify the loaded state's markup and the slot it occupies, and the single most useful next action.

### 2. Implement the empty state

- Mount it in the same container slot as the loaded content: a heading naming the situation, one sentence of explanation, and one primary action. Distinguish causes: first use gets "Create X", no results gets "Clear filters" or a revised query hint — not the same text for both.
- Name the region from a visible heading that stays in both states, using `aria-labelledby`. On initial load, expose the empty state through ordinary reading and navigation. For later updates, include an initially empty `aria-live="polite"` status element in the markup and add concise status text when the state changes.
- Use a native `<button>` for an in-place action or a link for navigation. Verify keyboard activation actually transitions the region out of the empty state (create the first item, clear the filter). If the focused action disappears, move focus to a meaningful element in the new state.
- Never fake progress: if the action is unavailable (no permission), say so instead of showing a dead button.

### 3. Verify the result

Run the reference fixture's Playwright script. It checks the region name, visible heading and explanation, and the empty state's geometry and horizontal overflow. Tab reaches the action, then Enter reveals the loaded content, moves focus to the first item, and updates the existing polite live region. The script checks the status markup and text change. Report the checks actually measured.

## Examples

```text
User request: "New accounts open the Spaces page and it's just white. Users think it's broken."
Inputs: the spaces list container; 'create space' action; Playwright 1.x with a local Chromium.
Expected result: the empty state shows a heading, one sentence, and a working Create action. Enter on the focused action reveals and focuses the first item and hides the empty state.
```

The runnable fixture, the bare-text baseline, and the exact commands are in [verify-empty-states.md](references/verify-empty-states.md).

## Limitations

- Covers one empty cause per state; multi-cause regions (first use vs. no results vs. no permission) need separate states, and the fixture exercises one.
- The fixture checks structure, reachability, and the transition; it does not judge whether the copy is good, and it does not measure real screen-reader announcements.
- Illustrations, onboarding tours, and permission-gated actions are not covered; the action's own behavior (creating real data) is the application's responsibility.
- Passing the fixture does not certify the copy or the visual design; only the measured wiring and behavior are established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. The fixture's action operates on synthetic local data only. No network, accounts, external data, or deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- NN/g: [Empty State Design](https://www.nngroup.com/articles/empty-state/) guidance
- MDN: [ARIA live regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions), [Region landmarks](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/region_role), [`<button>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button)
- WAI-ARIA Authoring Practices Guide: [Developing a keyboard interface](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/#kbd_focus_discernible_predictable)
- Related skills: `ux-copy`, `better-writing`, `react-ui-patterns`, `skeleton-loading-states`, `onboarding-cro`

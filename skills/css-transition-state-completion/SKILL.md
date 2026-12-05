---
name: css-transition-state-completion
description: "Fix animated UI that stays stuck when reduced motion skips a CSS transition, the transition is canceled, or the user reopens the panel before it closes."
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [css, animation, accessibility, browser-testing]
---

# Complete UI State Changes Across CSS Transitions

## Overview

Make a panel's final state follow the latest user action even when its exit transition never starts or is interrupted. Keep the animation for users who want it.

## When to Use

- A hidden or transparent panel stays mounted and occupies space after opting into reduced motion.
- An interrupted transition leaves the interface stuck in its closing state.
- A stale close callback hides a panel that the user has just reopened.

## Separate immediate and deferred state

1. Decide what changes immediately and what can wait for the visual exit. For a closing disclosure, set `aria-expanded="false"`, return focus when it is inside, and disable interaction with the closing content. Defer `hidden` while the exit is actually visible.
2. Register a distinct operation for each open or close request. Finishing an earlier exit must not hide the reopened panel. If unmounting destroys the owner, invalidate the operation there too.
3. Start the exit and inspect whether the expected CSS transition exists. Scope `getAnimations()` to the exiting element and match the property and effect target. Descendant animations and unrelated properties may finish at different times or never finish.

## Complete the current operation

- If the exit transition was skipped, finish the state change immediately. This covers no-motion styles, equal start and target values, and other cases where CSS produces no transition.
- When using the Web Animations objects, capture each selected transition's current `finished` promise. Treat a rejection from cancellation as a reason to finish the active close or follow the newer action, depending on which operation still owns the panel.
- With event listeners, `transitionend` alone misses cancellations and paths where no transition started. Handle `transitioncancel`, filter event target and property, and resolve the no-transition path separately.
- Avoid guessing completion by matching a timer to a CSS duration. Verify the final visibility, interaction state, and focus under reduced motion, cancellation, and reopening.

## Examples

Run the [disclosure exit fixture](references/verify-transition-completion.md). It exercises a normal exit, reduced motion, cancellation, and reopening during cancellation in an offline browser.

## Limitations

- The fixture covers one opacity transition on one disclosure in installed Chrome. Validate the target browsers, transition properties, and framework mounting lifecycle used by the actual app.
- A canceled transition should settle the operation only if the close is still current. Animation completion does not decide application state.

## Safety and side effects

Test on an isolated panel with no live writes. Maintain an operable keyboard path during and after the exit.

## Sources and related skills

- [CSS transition events](https://www.w3.org/TR/css-transitions-1/#transition-events)
- [CSS Transitions Level 2 and pending style changes](https://drafts.csswg.org/css-transitions-2/#requirements-on-pending-style-changes)
- [Web Animations and canceling an animation](https://www.w3.org/TR/web-animations-1/#canceling-an-animation-section)
- [Media Queries and reduced motion](https://www.w3.org/TR/mediaqueries-5/#prefers-reduced-motion)
- [Animate](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/animate/SKILL.md) covers broader motion design and interruption.
- [Remove Animations](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/remove-animations/SKILL.md) covers removing motion and cleaning up its dependent code.

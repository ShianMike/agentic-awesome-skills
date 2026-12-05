<!-- Skill-tree PRs: the three evidence sections below are required before merge. Short, truthful evidence is enough; explain any unrun tests. Drafts are welcome for feedback. -->

## Summary

Adds `skills/hover-independent-actions`: making hover-revealed row/card actions reachable by keyboard and touch. The workflow duplicates the hover reveal with `:focus-within`, adds a permanently visible rule under `@media (hover: none)`, keeps the browser's focus ring, and verifies all three input paths in a real browser. A runnable fixture measures the actions' computed opacity under keyboard focus, mouse hover, and a touch-enabled `(hover: none)` context, and demonstrates a hover-only baseline with invisible-but-focusable links. Affected path: `skills/hover-independent-actions/` (new).

## Change Classification

- [x] New skill
- [ ] Skill correction
- [ ] Upstream skill update
- [ ] Documentation or tooling

## Change evidence

No existing skill covers the reveal behavior of hover-gated actions. `better-accessibility` owns hit-area sizing and dialog focus, `fixing-accessibility` is a general audit, `responsive-nav-disclosure` (this contributor's pending skill) covers nav disclosures, and `improve-animations` covers hover styling as motion design; catalog searches found no skill measuring keyboard or touch visibility of hover-revealed controls, and open PRs were checked (none). Concrete use case: "Our file list shows Rename and Delete only on hover. Keyboard users tab into invisible links and mobile users see nothing." The fixture's baseline leaves the actions at opacity 0 while focused by keyboard and in a touch context; the corrected fixture shows them in both.

## Validation evidence

- Scope: `skills/hover-independent-actions/` (SKILL.md plus `references/verify-hover-actions.md`).
- Extracted the reference blocks with the fixture extractor into the worktree's gitignored `.tmp/` and ran `node .tmp/verify_hover_actions.js <fixture>` with Playwright 1.49.1 and headless Chromium 1148 (Chromium 131.0.0 dev-channel build) on Debian 13 x86_64, Node v22.23.5.
- Baseline run (`.tmp/hover-actions-broken.html`, `:hover` only): the keyboard-visibility check failed (focused action at opacity 0 — invisible but focusable) and the touch check failed (opacity 0 in a `hasTouch` context where `(hover: hover)` does not match); mouse hover passed; exit 1 (expected failure).
- Corrected run (`.tmp/hover-actions.html`, `:focus-within` + `@media (hover: none)`): all 5 checks passed (`ALL CHECKS PASSED`) — Tab reaches the Rename action which is visible (opacity 1) with a non-`none` outline, hover reveals the second row's actions, and in the touch context the actions are visible with no hover (`(hover: hover)` confirmed false); exit 0. A screenshot of the keyboard-focused state with visible actions was captured as supporting visual evidence.
- `npm run validate` (3282 skills passed), `npm run validate:references`, and `npm run security:docs` passed on the worktree with the committed skill present.
- Contributor preflight: `npm run pr:preflight -- --contributor --base upstream/main --head HEAD --body-file .tmp/pr-hover-independent-actions.md` on base `072faeadf356617684a0e69dc227614eb305e525` and head `9bcf3981edaebcabc5d823cec1661fefcdcb2719`; see the recorded log for the exit code.
- Not tested: real fingers on a real touch device, hybrid mouse+touch devices, WebKit and Firefox engines, tooltips with delays, long-press menus, and drag-to-reveal gestures; the fixture asserts three input paths in headless Chromium only.

## Source and operational boundaries

- Original work (`source: self`, `source_type: self`); no upstream repository, license file, or attribution required. Synthetic fixture content; no customer or private data.
- No accounts, connectors, or network access required. The verification runs a local browser against local files; nothing is sent outside the machine. Implementation use edits the user's project frontend code only when requested; no deployments, hosted workflows, or paid services. No affiliation with any service. Not applicable: external data recipients, costs/limits.

## Quality Bar Checklist

- [x] I read the quality bar and security guardrails and reviewed the complete changed skill bundle.
- [x] I ran the contribution preflight on the committed source head, or explained the exact blocker above.
- [x] I provided accurate change and validation evidence, including untested behavior.
- [x] I preserved source attribution and required license notices, and disclosed affiliation where applicable.
- [x] I kept generated artifacts and plugin mirrors out of this source PR.
- [x] I enabled maintainer edits where GitHub supports them.

<!-- Skill-tree PRs: the three evidence sections below are required before merge. Short, truthful evidence is enough; explain any unrun tests. Drafts are welcome for feedback. -->

## Summary

Adds `skills/responsive-nav-disclosure`: implementing and verifying an accessible responsive navigation disclosure — a `<button type="button">` toggle that exposes and updates `aria-expanded`, hides the collapsed panel with `display: none` so hidden links leave the tab order, keeps the browser's `:focus-visible` ring, and shows links at desktop width regardless of stored state. A runnable browser fixture with a naive baseline and a corrected page measures each claim at 375px and 1280px. Affected path: `skills/responsive-nav-disclosure/` (new).

## Change Classification

- [x] New skill
- [ ] Skill correction
- [ ] Upstream skill update
- [ ] Documentation or tooling

## Change evidence

No existing skill covers the responsive navigation disclosure itself. `fixing-accessibility` and `better-accessibility` provide generic audit guidance and dialog focus recipes; `hig-components-menus` documents Apple menu conventions. Nothing in the catalog measures a nav toggle's state, collapsed-panel tab order, and breakpoint behavior together, and open PRs were checked for nav work (none found). Concrete use case: "Below 720px our nav becomes a hamburger; tab focus disappears into invisible links and screen readers never announce whether it's open." The reference fixture demonstrates the failing naive pattern and the corrected disclosure with assertions for initial `aria-expanded`, click/Enter/Space toggling plus panel geometry, a non-`none` computed outline after keyboard focus, `Tab` skipping hidden links from the collapsed toggle, and desktop-width layout ignoring collapsed state.

## Validation evidence

- Scope: `skills/responsive-nav-disclosure/` (SKILL.md plus `references/verify-responsive-nav.md`).
- Extracted the reference blocks with `tooling/extract_block.py` into the worktree's gitignored `.tmp/` and ran `node .tmp/verify_nav.js <fixture>` with Playwright 1.49.1 and headless Chromium 1148 (Chromium 131.0.0 dev-channel build) on Debian 13 x86_64, Node v22.23.5.
- Baseline run (`.tmp/nav-broken.html`): 9 of 13 checks failed including `aria-expanded` exposure, click/Enter/Space state updates, focus-ring, and tab-order checks; exit code 1 (expected failure).
- Corrected run (`.tmp/nav-disclosure.html`): all 13 checks passed (`ALL CHECKS PASSED`); exit code 0. Screenshots of the open 375px panel and the 1280px layout were captured as supporting visual evidence.
- `npm run validate` (3267 skills passed), `npm run validate:references`, and `npm run security:docs` passed on the worktree with the committed skill present.
- Contributor preflight: `npm run pr:preflight -- --contributor --base upstream/main --head HEAD --body-file .tmp/pr-responsive-nav-disclosure.md` on base `9e05ce648f142a2231fa2f616bb0928f535e0fd7` and head `707ba3367353b53f87d046f7000bf9823618e61a`; see the recorded log for the exit code.
- Not tested: VoiceOver/NVDA/TalkBack announcements, WebKit and Firefox engines, touch/gesture behavior, and multi-level menus; the fixture asserts rendered behavior in headless Chromium only.

## Source and operational boundaries

- Original work (`source: self`, `source_type: self`); no upstream repository, license file, or attribution required. Synthetic fixture content; no customer or private data.
- No accounts, connectors, or network access required. The verification runs a local browser against local files; nothing is sent outside the machine. Implementation use edits the user's project frontend files only when requested; no deployments, hosted workflows, or paid services. No affiliation with any service. Not applicable: external data recipients, costs/limits.

## Quality Bar Checklist

- [x] I read the quality bar and security guardrails and reviewed the complete changed skill bundle.
- [x] I ran the contribution preflight on the committed source head, or explained the exact blocker above.
- [x] I provided accurate change and validation evidence, including untested behavior.
- [x] I preserved source attribution and required license notices, and disclosed affiliation where applicable.
- [x] I kept generated artifacts and plugin mirrors out of this source PR.
- [x] I enabled maintainer edits where GitHub supports them.

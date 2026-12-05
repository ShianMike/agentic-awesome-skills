<!-- Skill-tree PRs: the three evidence sections below are required before merge. Short, truthful evidence is enough; explain any unrun tests. Drafts are welcome for feedback. -->

## Summary

Adds `skills/skeleton-loading-states`: skeleton loading placeholders that reserve the loaded content's geometry so the container's bounding box is identical before and after the data arrives. The workflow pairs each loaded element with a same-sized skeleton shape, carries loading semantics with `aria-busy` and a visually hidden `role="status"` announcement, respects `prefers-reduced-motion` for the shimmer, and removes the skeleton in one DOM update. A runnable browser fixture measures container geometry across the swap and demonstrates a spinner baseline that reflows the page. Affected path: `skills/skeleton-loading-states/` (new).

## Change Classification

- [x] New skill
- [ ] Skill correction
- [ ] Upstream skill update
- [ ] Documentation or tooling

## Change evidence

No existing skill implements or measures a layout-stable skeleton loading state. `skeleton-first` is an unrelated data/AI workflow skill; `react-ui-patterns`, `angular-ui-patterns`, and `ask-sonner` document component-library loading components for their frameworks; `ux-copy` and `better-writing` cover loading/empty wording only; the web-performance skills cover page-level CLS budgets, not the loading region's construction. Nothing measures the container box across the skeleton-to-content swap or the loading announcement wiring. Concrete use case: "Our profile card shows a spinner and then the whole page jumps when the data lands." The fixture's naive baseline reflows the card on every load; the corrected fixture keeps an identical container box.

## Validation evidence

- Scope: `skills/skeleton-loading-states/` (SKILL.md plus `references/verify-skeleton-loading.md`).
- Extracted the reference blocks with the fixture extractor into the worktree's gitignored `.tmp/` and ran `node .tmp/verify_skeleton.js <fixture>` with Playwright 1.49.1 and headless Chromium 1148 (Chromium 131.0.0 dev-channel build) on Debian 13 x86_64, Node v22.23.5.
- Baseline run (`.tmp/skeleton-card-broken.html`, centered spinner): 5 of 10 checks failed — `aria-busy` exposure, `role="status"` announcement, identical container box across the swap (reflow observed), reload `aria-busy`, and reduced-motion shimmer handling; exit 1 (expected failure).
- Corrected run (`.tmp/skeleton-card.html`): all 10 checks passed (`ALL CHECKS PASSED`) — skeleton visible while loading, `aria-busy="true"` with status text, identical container height/width before and after the swap, `aria-busy` removed and skeleton replaced after load, reload restores the loading state, and the shimmer's computed `animationName` is `none` under emulated `prefers-reduced-motion: reduce`; exit 0. Screenshots of the skeleton and loaded states were captured as supporting visual evidence.
- `npm run validate` (3272 skills passed), `npm run validate:references`, and `npm run security:docs` passed on the worktree with the committed skill present.
- Contributor preflight: `npm run pr:preflight -- --contributor --base upstream/main --head HEAD --body-file .tmp/pr-skeleton-loading-states.md` on base `c7c3940582eff1288064b16db952ec9e1d709139` and head `87840005f3ea647db7fc91a3ad99cbb68afadd6c`; see the recorded log for the exit code.
- Not tested: WebKit and Firefox engines, real network timing and Lighthouse CLS tooling, streaming/infinite-scroll lists, screen-reader announcement behavior, and a real OS reduced-motion setting (media query emulation only).

## Source and operational boundaries

- Original work (`source: self`, `source_type: self`); no upstream repository, license file, or attribution required. Synthetic fixture content; no customer or private data.
- No accounts, connectors, or network access required. The verification runs a local browser against local files with synthetic data; nothing is sent outside the machine. Implementation use edits the user's project frontend code only when requested; no deployments, hosted workflows, or paid services. No affiliation with any service. Not applicable: external data recipients, costs/limits.

## Quality Bar Checklist

- [x] I read the quality bar and security guardrails and reviewed the complete changed skill bundle.
- [x] I ran the contribution preflight on the committed source head, or explained the exact blocker above.
- [x] I provided accurate change and validation evidence, including untested behavior.
- [x] I preserved source attribution and required license notices, and disclosed affiliation where applicable.
- [x] I kept generated artifacts and plugin mirrors out of this source PR.
- [x] I enabled maintainer edits where GitHub supports them.

<!-- Skill-tree PRs: the three evidence sections below are required before merge. Short, truthful evidence is enough; explain any unrun tests. Drafts are welcome for feedback. -->

## Summary

Adds `skills/container-query-cards`: making one card component adapt to the width of its container instead of the viewport. The workflow declares `container-type: inline-size` on the card, writes the horizontal layout inside `@container (min-width: ...)`, and keeps viewport media queries for page regions only. A runnable browser fixture places the same card in a ~924px main column and a 300px sidebar at one viewport width and measures both layouts, demonstrating a viewport-media-query baseline that renders the sidebar card horizontally. Affected path: `skills/container-query-cards/` (new).

## Change Classification

- [x] New skill
- [ ] Skill correction
- [ ] Upstream skill update
- [ ] Documentation or tooling

## Change evidence

No existing skill provides an implementation procedure or fixture for container queries. `better-layout` states the preference ("prefer container queries for component-level adaptation") as guidance only, with no workflow, no `container-type`/`@container` recipe, and no measurement; `tailwind-patterns` mentions the Tailwind utility spelling; catalog searches for container queries found no dedicated skill and open PRs were checked (none). Concrete use case: "Our article cards look great in the feed but awful squeezed into the right sidebar on desktop — the thumbnail is a sliver." The fixture's baseline (`@media (min-width: 720px)`) lays the sidebar card out horizontally at a 1280px viewport, leaving the text a cramped column; the container-query version stacks the same markup inside its 300px container while the main-column card stays horizontal.

## Validation evidence

- Scope: `skills/container-query-cards/` (SKILL.md plus `references/verify-container-cards.md`).
- Extracted the reference blocks with the fixture extractor into the worktree's gitignored `.tmp/` and ran `node .tmp/verify_container_cards.js <fixture>` with Playwright 1.49.1 and headless Chromium 1148 (Chromium 131.0.0 dev-channel build) on Debian 13 x86_64, Node v22.23.5.
- Baseline run (`.tmp/container-cards-broken.html`, viewport media query): the sidebar assertion failed — the same-markup card rendered horizontally (not stacked) inside its 300px column — while the main-column card passed; exit 1 (expected failure).
- Corrected run (`.tmp/container-cards.html`, `container-type: inline-size` + `@container (min-width: 400px)`): all 5 checks passed (`ALL CHECKS PASSED`) — main card 924px and horizontal, sidebar card 300px and stacked, no horizontal overflow; exit 0. Screenshots of both variants at 1280px were captured as supporting visual evidence.
- `npm run validate` (3275 skills passed), `npm run validate:references`, and `npm run security:docs` passed on the worktree with the committed skill present.
- Contributor preflight: `npm run pr:preflight -- --contributor --base upstream/main --head HEAD --body-file .tmp/pr-container-query-cards.md` on base `fdb5b819dec1eff776ccc80f52fc8077672fd7e5` and head `6549ce49dd5a93e6eb9c31ec7a891c147b67fec1`; see the recorded log for the exit code.
- Not tested: WebKit and Firefox engines, named/style/scroll containers, container units (`cqw`), nested containers, 200%-zoom reflow, and CMS-driven dynamic widths; the fixture asserts two placements at one viewport width in headless Chromium only.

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

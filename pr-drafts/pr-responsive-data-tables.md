<!-- Skill-tree PRs: the three evidence sections below are required before merge. Short, truthful evidence is enough; explain any unrun tests. Drafts are welcome for feedback. -->

## Summary

Adds `skills/responsive-data-tables`: turning a wide HTML data table into stacked, labeled cards below a breakpoint from a single markup source. Each cell carries its header text in `data-label` rendered by `td::before`, the real `<thead>` stays in the DOM and the accessibility tree but leaves the visual flow, and the page never overflows the viewport. Above the breakpoint the table renders normally with aligned columns and no leaked labels. A runnable browser fixture measures both layouts and demonstrates a naive wide-table baseline that drags the whole page sideways. Affected path: `skills/responsive-data-tables/` (new).

## Change Classification

- [x] New skill
- [ ] Skill correction
- [ ] Upstream skill update
- [ ] Documentation or tooling

## Change evidence

No existing skill covers the responsive presentation of data tables. Searches across the catalog found nothing for data tables, table layouts, `overflow-x`/stacking patterns, or container queries applied to tables; `react-ui-patterns` and `angular-ui-patterns` document component-library data grids, `better-layout` owns general spacing/RTL, and no open PR addresses tables. Concrete use case: "Our pricing table is unreadable on phones — users scroll sideways and miss the Plan column entirely." The fixture's naive baseline (640px `min-width`, `white-space: nowrap`) produces `scrollWidth` overflow on a 375px viewport and no per-cell labels; the corrected fixture passes all geometry and label assertions.

## Validation evidence

- Scope: `skills/responsive-data-tables/` (SKILL.md plus `references/verify-responsive-table.md`).
- Extracted the reference blocks with the fixture extractor into the worktree's gitignored `.tmp/` and ran `node .tmp/verify_table.js <fixture>` with Playwright 1.49.1 and headless Chromium 1148 (Chromium 131.0.0 dev-channel build) on Debian 13 x86_64, Node v22.23.5.
- Baseline run (`.tmp/responsive-table-broken.html`): 5 of 10 checks failed — page horizontal overflow at 375px, restacked display, clipped `thead` pattern, per-cell `data-label` rendering, and rows fitting the viewport; exit 1 (expected failure).
- Corrected run (`.tmp/responsive-table.html`): all 10 checks passed (`ALL CHECKS PASSED`) — at 375px no overflow (`scrollWidth <= innerWidth`), `display: block` restack, `thead` present but positioned out of flow, correct `::before` label per cell (`"Name"`/`"Role"`/`"Region"`/`"Status"`), stacked rows inside the viewport; at 1280px `display: table`, header cells aligned with data columns within 1px, visible header row, and `::before` content `none`; exit 0. Screenshots of the 375px stacked and 1280px table layouts were captured as supporting visual evidence.
- `npm run validate` (3273 skills passed), `npm run validate:references`, and `npm run security:docs` passed on the worktree with the committed skill present.
- Contributor preflight: `npm run pr:preflight -- --contributor --base upstream/main --head HEAD --body-file .tmp/pr-responsive-data-tables.md` on base `184693f5f1b44a2902d66295a3e75172a4bb165a` and head `ec43c1591a2c72492fc7088c03f766b29e8da0a2`; see the recorded log for the exit code.
- Not tested: WebKit and Firefox engines, intermediate viewport widths, right-to-left layouts, `colspan`/`rowspan`/multi-level headers, sticky columns, sorting/filtering behavior, and real screen-reader table navigation; the fixture asserts the listed behaviors at two widths in headless Chromium only.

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

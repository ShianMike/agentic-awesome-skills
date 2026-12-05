<!-- Skill-tree PRs: the three evidence sections below are required before merge. Short, truthful evidence is enough; explain any unrun tests. Drafts are welcome for feedback. -->

## Summary

Adds `skills/localized-date-entry`: locale-aware free-text date entry for forms. The page derives the expected date pattern from `Intl.DateTimeFormat` for the active locale, shows it as the input's placeholder, parses typed input against that pattern with real range checks (month 1-12, day exists in the month), announces rejection through an accessible `role="alert"` error with `aria-invalid` and `aria-describedby`, and exposes one canonical `YYYY-MM-DD` value for storage. A runnable browser fixture with a naive `new Date(value)` baseline demonstrates the difference across `de-DE`, `en-US`, and `ja-JP`. Affected path: `skills/localized-date-entry/` (new).

## Change Classification

- [x] New skill
- [ ] Skill correction
- [ ] Upstream skill update
- [ ] Documentation or tooling

## Change evidence

No existing skill covers typed date entry across locales. `i18n-localization` owns translation files and RTL at the framework level; PR #2820 (`date input calendar values`) owns preserving the selected day through a native `<input type="date">` across time zones — a different failure (instant interpretation, not typed format parsing). Nothing measures per-locale placeholder, parse order, or range validation of typed dates; open PRs were checked (none for date entry). Concrete use case: "German users get 'Invalid Date' typing 13.02.2026 into our date field, and 03/04/2026 is read as March 4 for everyone." The fixture's baseline also demonstrates V8 silently accepting `04/31/2026` (rolls to May 1) and rejecting valid German `13.02.2026` outright.

## Validation evidence

- Scope: `skills/localized-date-entry/` (SKILL.md plus `references/verify-date-entry.md`).
- Extracted the reference blocks with the fixture extractor into the worktree's gitignored `.tmp/` and ran `node .tmp/verify_date_entry.js <fixture>` with Playwright 1.49.1 and headless Chromium 1148 (Chromium 131.0.0 dev-channel build) on Debian 13 x86_64, Node v22.23.5, in `de-DE`, `en-US`, and `ja-JP` browser contexts.
- Baseline run (`.tmp/date-entry-broken.html`): 7 of 12 checks failed — per-locale placeholders, German valid-date acceptance, and impossible-date rejections (`04/31/2026`, `31.02.2026`, `02/13/2026` in de, `2026/2/30` in ja) — exit 1 (expected failure).
- Corrected run (`.tmp/date-entry.html`): all 12 checks passed (`ALL CHECKS PASSED`) — placeholder order, valid-date acceptance to canonical `2026-02-13`, and announced rejection with cleared result in all three locales; exit 0. Screenshots of the German valid and rejected states were captured as supporting visual evidence.
- `npm run validate` (3267 skills passed), `npm run validate:references`, and `npm run security:docs` passed on the worktree with the committed skill present.
- Contributor preflight: `npm run pr:preflight -- --contributor --base upstream/main --head HEAD --body-file .tmp/pr-localized-date-entry.md` on base `0eeae4206ca3429e4bf99a9cfb5efa689bddaf80` and head `3ee572a9cd30cee5a4842b427b216fe3e5aada38`; see the recorded log for the exit code.
- Not tested: other locales, WebKit and Firefox engines, full-width digits, non-Gregorian calendars, two-digit years, month-name formats, real screen-reader announcements, and mobile on-screen keyboards; the fixture asserts the listed behaviors in headless Chromium for three locales only.

## Source and operational boundaries

- Original work (`source: self`, `source_type: self`); no upstream repository, license file, or attribution required. Synthetic fixture content; no customer or private data.
- No accounts, connectors, or network access required. The verification runs a local browser against local files; nothing is sent outside the machine. Implementation use edits the user's project form code only when requested; no deployments, hosted workflows, or paid services. No affiliation with any service. Not applicable: external data recipients, costs/limits.

## Quality Bar Checklist

- [x] I read the quality bar and security guardrails and reviewed the complete changed skill bundle.
- [x] I ran the contribution preflight on the committed source head, or explained the exact blocker above.
- [x] I provided accurate change and validation evidence, including untested behavior.
- [x] I preserved source attribution and required license notices, and disclosed affiliation where applicable.
- [x] I kept generated artifacts and plugin mirrors out of this source PR.
- [x] I enabled maintainer edits where GitHub supports them.

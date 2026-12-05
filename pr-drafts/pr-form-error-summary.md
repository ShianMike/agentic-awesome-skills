<!-- Skill-tree PRs: the three evidence sections below are required before merge. Short, truthful evidence is enough; explain any unrun tests. Drafts are welcome for feedback. -->

## Summary

Adds `skills/form-error-summary`: understandable recovery from failed form submits. On failure the page renders a focusable error summary at the top of the form with one link per invalid field, moves focus to the summary, marks failed inputs with `aria-invalid` and inline messages via `aria-describedby`, keeps every typed value, and clears the summary once the fields are fixed. A runnable browser fixture drives the failed submit with the keyboard and measures the whole recovery path, demonstrating a generic-error baseline ("Invalid form.") that leaves users hunting field by field. Affected path: `skills/form-error-summary/` (new).

## Change Classification

- [x] New skill
- [ ] Skill correction
- [ ] Upstream skill update
- [ ] Documentation or tooling

## Change evidence

No existing skill covers the error-summary recovery pattern. `better-accessibility`'s forms reference covers labeling, inline error wiring, and "focus the first invalid field" but not the summary component, its per-field links, or the summary-first focus flow; `ux-copy`/`better-writing` own error wording; `frontend-data-contracts` owns server-side validation contracts; catalog searches found no error-summary skill and open PRs were checked (none). Concrete use case: "Users submit our signup form, see 'Invalid form', and have no idea which field is wrong. Some give up." The fixture's generic baseline fails the summary, focus, link, and marking assertions while the corrected fixture passes the full recovery path including value preservation and summary clearing.

## Validation evidence

- Scope: `skills/form-error-summary/` (SKILL.md plus `references/verify-error-summary.md`).
- Extracted the reference blocks with the fixture extractor into the worktree's gitignored `.tmp/` and ran `node .tmp/verify_error_summary.js <fixture>` with Playwright 1.49.1 and headless Chromium 1148 (Chromium 131.0.0 dev-channel build) on Debian 13 x86_64, Node v22.23.5.
- Baseline run (`.tmp/error-summary-broken.html`, generic "Invalid form." paragraph): 7 of 8 checks failed — no summary, no focus move, no per-field links, no `aria-invalid`, no `aria-describedby` wiring, no link-to-field focus, no clearing behavior (typed values did survive, the one thing it got right); exit 1 (expected failure).
- Corrected run (`.tmp/error-summary.html`): all 8 checks passed (`ALL CHECKS PASSED`) — the summary appears and receives focus after a keyboard submit, lists one link per failed field (2), marks the email `aria-invalid="true"` with a wired inline message, preserves both typed values, focuses the failing field when the summary link is activated with Enter, and clears the summary plus field marks after the corrected submit; exit 0. A screenshot of the shown summary was captured as supporting visual evidence.
- `npm run validate` (3285 skills passed), `npm run validate:references`, and `npm run security:docs` passed on the worktree with the committed skill present.
- Contributor preflight: `npm run pr:preflight -- --contributor --base upstream/main --head HEAD --body-file .tmp/pr-form-error-summary.md` on base `7ffe1b4369f3d81eb89407cfbdd7febfa13364f2` and head `fe4cfaefff4fe56cd52e8a2c4e626cd1968aa5e6`; see the recorded log for the exit code.
- Not tested: real screen-reader output, server-side validation flows, async field validation, multi-step wizards, file inputs, cross-field rules (e.g. password confirmation), error copy quality, WebKit and Firefox engines, and mobile keyboards; the fixture drives a synthetic two-field client-side form in headless Chromium only.

## Source and operational boundaries

- Original work (`source: self`, `source_type: self`); no upstream repository, license file, or attribution required. Synthetic fixture content; no customer or private data.
- No accounts, connectors, or network access required. The verification runs a local browser against a local file with synthetic input; the form submits nowhere and no data leaves the machine. Implementation use edits the user's project form code only when requested; no deployments, hosted workflows, or paid services. No affiliation with any service. Not applicable: external data recipients, costs/limits.

## Quality Bar Checklist

- [x] I read the quality bar and security guardrails and reviewed the complete changed skill bundle.
- [x] I ran the contribution preflight on the committed source head, or explained the exact blocker above.
- [x] I provided accurate change and validation evidence, including untested behavior.
- [x] I preserved source attribution and required license notices, and disclosed affiliation where applicable.
- [x] I kept generated artifacts and plugin mirrors out of this source PR.
- [x] I enabled maintainer edits where GitHub supports them.

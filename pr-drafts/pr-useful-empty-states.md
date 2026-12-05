<!-- Skill-tree PRs: the three evidence sections below are required before merge. Short, truthful evidence is enough; explain any unrun tests. Drafts are welcome for feedback. -->

## Summary

Adds `skills/useful-empty-states`: implementing first-use and no-results empty states that explain the emptiness and offer one working action. The empty state mounts in the same slot as the loaded content with a heading naming the situation, one sentence of explanation, one primary action that is keyboard-operable and actually transitions the region out of the empty state, and polite announcement via `aria-live`. A runnable browser fixture measures the structure, reachability, announcement, and transition, and demonstrates a bare "No items." baseline that leaves users stuck. Affected path: `skills/useful-empty-states/` (new).

## Change Classification

- [x] New skill
- [ ] Skill correction
- [ ] Upstream skill update
- [ ] Documentation or tooling

## Change evidence

Existing coverage is wording- or component-level: `ux-copy` and `better-writing` generate empty-state text, `react-ui-patterns`/`shadcn` document component-library empty components, and design skills mention empty states as taste guidance. No skill provides the implementation procedure or measures the wiring (heading, explanation, action reachability, keyboard operation, live announcement, and the transition out of the empty state); open PRs were checked (none for empty states). Concrete use case: "New accounts open the Spaces page and it's just white. Users think it's broken." The fixture's bare-text baseline fails the heading, explanation, announcement, action-reachability, and transition assertions; the corrected fixture passes all of them.

## Validation evidence

- Scope: `skills/useful-empty-states/` (SKILL.md plus `references/verify-empty-states.md`).
- Extracted the reference blocks with the fixture extractor into the worktree's gitignored `.tmp/` and ran `node .tmp/verify_empty_state.js <fixture>` with Playwright 1.49.1 and headless Chromium 1148 (Chromium 131.0.0 dev-channel build) on Debian 13 x86_64, Node v22.23.5.
- Baseline run (`.tmp/empty-state-broken.html`, bare "No items." text): 5 of 7 checks failed — heading, explanation, `aria-live="polite"`, first keyboard-reachable control, and the Enter-transition check; exit 1 (expected failure).
- Corrected run (`.tmp/empty-state.html`): all 7 checks passed (`ALL CHECKS PASSED`) — heading and explanation present with content, polite announcement on the region, visible geometry without overflow, `Tab` reaches the create action first, and `Enter` on the focused action reveals the first list item and hides the empty state; exit 0. Screenshots of both variants were captured as supporting visual evidence.
- `npm run validate` (3280 skills passed), `npm run validate:references`, and `npm run security:docs` passed on the worktree with the committed skill present.
- Contributor preflight: `npm run pr:preflight -- --contributor --base upstream/main --head HEAD --body-file .tmp/pr-useful-empty-states.md` on base `68c4c31de2b6617e08c7094dcc97bc9163e910de` and head `5f80d8735b5d1f68a1dee5a4b21c694f189e23bf`; see the recorded log for the exit code.
- Not tested: real screen-reader announcements, multiple empty causes in one region, illustrations and onboarding tours, permission-gated actions, WebKit and Firefox engines, and copy quality (asserted presence, not goodness); the fixture exercises one synthetic region in headless Chromium only.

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

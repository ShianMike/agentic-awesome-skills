<!-- Skill-tree PRs: the three evidence sections below are required before merge. Short, truthful evidence is enough; explain any unrun tests. Drafts are welcome for feedback. -->

## Summary

Adds `skills/theme-token-switching`: switching light and dark themes through one token mechanism. Theme tokens and `color-scheme` live under a single `data-theme` attribute selector, the OS preference initializes the attribute once at load, and one toggle is authoritative afterwards. A runnable browser fixture measures the rendered tokens, `color-scheme`, WCAG AA text contrast in both themes, and the toggle's authority under an emulated dark OS, demonstrating the dual-mechanism baseline (tokens under both `prefers-color-scheme` and a class) whose light toggle silently does nothing on a dark-configured OS. Affected path: `skills/theme-token-switching/` (new).

## Change Classification

- [x] New skill
- [ ] Skill correction
- [ ] Upstream skill update
- [ ] Documentation or tooling

## Change evidence

Existing coverage treats theming from other angles: `design-token-contrast` measures WCAG contrast per token pair, `better-colors` lists the dual-mechanism anti-pattern ("color tokens set under both `prefers-color-scheme` and a `.dark` class — pick one switching mechanism") as a one-line guideline without an implementation or measurement, and `design-system`/`tailwind-design-system` own token naming and ramps. No skill implements or measures the switching mechanism itself — initial OS sync, toggle authority, `color-scheme` following the tokens — and open PRs were checked (none for theme switching). Concrete use case: "Dark mode follows my OS, but clicking the light toggle does nothing — the page stays dark." The fixture's baseline fails exactly those toggle-authority assertions; the corrected fixture passes them.

## Validation evidence

- Scope: `skills/theme-token-switching/` (SKILL.md plus `references/verify-theme-switching.md`).
- Extracted the reference blocks with the fixture extractor into the worktree's gitignored `.tmp/` and ran `node .tmp/verify_theme.js <fixture>` with Playwright 1.49.1 and headless Chromium 1148 (Chromium 131.0.0 dev-channel build) on Debian 13 x86_64, Node v22.23.5, in a `colorScheme: 'dark'` context.
- Baseline run (`.tmp/theme-switch-broken.html`, tokens under both the media query and a class): 3 of 8 checks failed — after the toggle removed the dark class under the dark OS the background stayed `rgb(20, 20, 26)` instead of `rgb(255, 255, 255)`, `color-scheme` stayed `dark`, and the second click did not return dark; exit 1 (expected failure).
- Corrected run (`.tmp/theme-switch.html`, single `data-theme` mechanism): all 8 checks passed (`ALL CHECKS PASSED`) — dark tokens and `color-scheme: dark` on first load under the dark OS, toggle switches to light tokens and `color-scheme: light` with `aria-pressed="false"`, contrast 17.40:1 in light and 16.12:1 in dark (AA), and the second click returns dark; exit 0. Screenshots of both variants after toggling were captured as supporting visual evidence.
- `npm run validate` (3284 skills passed), `npm run validate:references`, and `npm run security:docs` passed on the worktree with the committed skill present.
- Contributor preflight: `npm run pr:preflight -- --contributor --base upstream/main --head HEAD --body-file .tmp/pr-theme-token-switching.md` on base `197436a6645a1e73837e8ac130fabd9b5d0666ca` and head `d3123a96000c80c6fec52f085ea7dfa999640b86`; see the recorded log for the exit code.
- Not tested: flash-of-wrong-theme timing (pre-paint blocking scripts), persistence across reloads, three-or-more themes, framework theme plugin specifics, WebKit and Firefox engines, and full design-system token audits (scope of `design-token-contrast`); the fixture asserts the page background and body text tokens in headless Chromium only.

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

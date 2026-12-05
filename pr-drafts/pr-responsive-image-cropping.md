<!-- Skill-tree PRs: the three evidence sections below are required before merge. Short, truthful evidence is enough; explain any unrun tests. Drafts are welcome for feedback. -->

## Summary

Adds `skills/responsive-image-cropping`: keeping a hero image's subject inside the `object-fit: cover` crop on every viewport. The workflow computes the cover scale and crop window per breakpoint, positions it with `object-position` so the subject stays in frame, and verifies the rendered result by screenshotting the hero at 375px and 1280px and counting the subject's pixels in a canvas. A runnable fixture demonstrates a center-crop baseline whose subject disappears entirely at 375px and the corrected positioning that keeps it visible. Affected path: `skills/responsive-image-cropping/` (new).

## Change Classification

- [x] New skill
- [ ] Skill correction
- [ ] Upstream skill update
- [ ] Documentation or tooling

## Change evidence

No existing skill covers crop geometry for fixed-height hero images. `seo-images` and the web-performance skills cover `srcset`/`sizes` resolution choice and download size, not which part of the source image is visible; `better-layout` owns general spacing; `slideshow` covers galleries; `image-studio`-class skills generate images rather than crop existing ones. Nothing measures whether the subject survives the crop at narrow widths, and open PRs were checked (none for image cropping). Concrete use case: "On phones our team hero crops everyone out of the frame — just pavement shows." The fixture's baseline renders 0 subject pixels at 375px; the corrected `object-position: 12% 50%` renders 2620.

## Validation evidence

- Scope: `skills/responsive-image-cropping/` (SKILL.md plus `references/verify-image-cropping.md`).
- Extracted the reference blocks with the fixture extractor into the worktree's gitignored `.tmp/` and ran `node .tmp/verify_crop.js <fixture>` with Playwright 1.49.1 and headless Chromium 1148 (Chromium 131.0.0 dev-channel build) on Debian 13 x86_64, Node v22.23.5.
- Baseline run (`.tmp/hero-crop-broken.html`, default center crop): the 375px subject-visibility check failed with 0 subject pixels counted in the rendered frame (cover scale 0.5 centers the 600px crop window on source x 225-975, excluding the subject at x=100, r=60); exit 1 (expected failure). Desktop checks passed at both widths' geometry.
- Corrected run (`.tmp/hero-crop.html`, `object-position: 12% 50%`): all 4 checks passed (`ALL CHECKS PASSED`) — hero fills the viewport without overflow, subject visible at 375px (2620 pixels counted) and at 1280px (12800 pixels counted), 400px-tall desktop box; exit 0. Screenshots of both variants at 375px were captured as supporting visual evidence.
- `npm run validate` (3273 skills passed), `npm run validate:references`, and `npm run security:docs` passed on the worktree with the committed skill present.
- Contributor preflight: `npm run pr:preflight -- --contributor --base upstream/main --head HEAD --body-file .tmp/pr-responsive-image-cropping.md` on base `184693f5f1b44a2902d66295a3e75172a4bb165a` and head `90e147fb9497db1a87478b0fc20bf9666e320e77`; see the recorded log for the exit code.
- Not tested: WebKit and Firefox engines, DPR > 1 rendering, `<picture>` art direction with separate crops, `aspect-ratio`-varied boxes, real photographic subjects with unknown positions, and intermediate widths; the fixture asserts a synthetic SVG marker at two widths in headless Chromium only.

## Source and operational boundaries

- Original work (`source: self`, `source_type: self`); no upstream repository, license file, or attribution required. Synthetic inline SVG fixture; no customer or private data.
- No accounts, connectors, or network access required. The verification runs a local browser against local files; nothing is sent outside the machine. Implementation use edits the user's project frontend code only when requested; no deployments, hosted workflows, or paid services. No affiliation with any service. Not applicable: external data recipients, costs/limits.

## Quality Bar Checklist

- [x] I read the quality bar and security guardrails and reviewed the complete changed skill bundle.
- [x] I ran the contribution preflight on the committed source head, or explained the exact blocker above.
- [x] I provided accurate change and validation evidence, including untested behavior.
- [x] I preserved source attribution and required license notices, and disclosed affiliation where applicable.
- [x] I kept generated artifacts and plugin mirrors out of this source PR.
- [x] I enabled maintainer edits where GitHub supports them.

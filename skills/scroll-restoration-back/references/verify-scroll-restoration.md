# Verify scroll restoration on Back in a real browser

This reference contains fixture pages for a cross-document scenario — a long list page, a baseline list that breaks restoration, and a shared detail page — plus a Playwright script that scrolls, follows a link, presses Back, and measures the restored position. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

Extract the blocks with these targets (all in the worktree's `.tmp/`):

- `html` block 0 → `.tmp/list.html` (corrected)
- `html` block 1 → `.tmp/list-broken.html` (baseline)
- `html` block 2 → `.tmp/detail.html` (shared by both runs)
- `javascript` block 0 → `.tmp/verify_restore.js`

## Corrected list page (passes)

Extract to `.tmp/list.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Changelog</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  p { height: 60px; margin: 0 0 8px; }
</style>
</head>
<body>
<h1>Changelog</h1>
<script>
  for (let i = 1; i <= 60; i += 1) {
    const p = document.createElement('p');
    const a = document.createElement('a');
    a.href = 'detail.html';
    a.textContent = `Entry ${i}: open the release note.`;
    p.appendChild(a);
    document.body.appendChild(p);
  }
</script>
</body>
</html>
```

## Naive baseline list page (fails)

Extract to `.tmp/list-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Changelog (manual, never restored)</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  p { height: 60px; margin: 0 0 8px; }
</style>
</head>
<body>
<h1>Changelog</h1>
<script>
  history.scrollRestoration = 'manual';
  for (let i = 1; i <= 60; i += 1) {
    const p = document.createElement('p');
    const a = document.createElement('a');
    a.href = 'detail.html';
    a.textContent = `Entry ${i}: open the release note.`;
    p.appendChild(a);
    document.body.appendChild(p);
  }
</script>
</body>
</html>
```

The baseline sets `history.scrollRestoration = 'manual'` and never restores: every Back lands at the top.

## Shared detail page

Extract to `.tmp/detail.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Release note</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  p { height: 40px; }
</style>
</head>
<body>
<h1>Release note</h1>
<script>
  for (let i = 1; i <= 30; i += 1) {
    const p = document.createElement('p');
    p.textContent = `Detail paragraph ${i}.`;
    document.body.appendChild(p);
  }
</script>
<p>Press Back to return to your position in the changelog.</p>
</body>
</html>
```

## Verification script

Extract to `.tmp/verify_restore.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_restore.js .tmp/list.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_restore.js <list-page.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage({ viewport: { width: 800, height: 600 } });
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Scroll deep into the list
  await page.evaluate(() => window.scrollTo(0, 2000));
  await page.waitForTimeout(150);
  const before = await page.evaluate(() => window.scrollY);
  expect('scrolled to a deep position (2000px)', before, Math.abs(before - 2000) < 2);

  // Follow a link to the detail page (leaving the list entirely)
  await page.locator('p a').nth(30).click();
  await page.waitForTimeout(300);
  const onDetail = await page.evaluate(() => document.title);
  expect('navigated to the detail page', onDetail, onDetail === 'Release note');

  // Press Back: the deep position must come back
  await page.goBack();
  await page.waitForTimeout(400);
  const restored = await page.evaluate(() => window.scrollY);
  expect(`Back restores the deep position (~2000px, got ${Math.round(restored)})`, restored,
    Math.abs(restored - 2000) < 100);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both list pages and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_restore.js .tmp/list-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_restore.js .tmp/list.html        # corrected: expect exit 0
```

The baseline must fail the restoration assertion (Back lands near the top, not 2000px); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

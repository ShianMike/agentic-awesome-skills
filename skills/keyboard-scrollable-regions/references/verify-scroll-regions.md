# Verify a keyboard-scrollable region in a real browser

This reference contains a corrected fixture page, an unreachable baseline, and a Playwright script that drives Tab and arrow keys against a horizontal card strip. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/scroll-region.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Keyboard-scrollable strip</title>
<style>
  body { font-family: sans-serif; margin: 16px; }
  h1 { font-size: 18px; }
  #strip {
    display: flex;
    gap: 12px;
    overflow-x: auto;
    overscroll-behavior: contain;
    padding: 8px 4px;
    max-width: 420px;
  }
  #strip:focus-visible { outline: 2px solid #345; outline-offset: -2px; }
  .card { flex: 0 0 180px; height: 100px; border: 1px solid #ccc; border-radius: 8px; padding: 12px; }
</style>
</head>
<body>
<h1>Team courses</h1>
<div id="strip" tabindex="0" role="region" aria-label="Featured courses" aria-describedby="strip-hint">
  <div class="card">Accessibility basics</div>
  <div class="card">CSS layout deep-dive</div>
  <div class="card">Writing for interfaces</div>
  <div class="card">Performance profiling</div>
</div>
<p id="strip-hint" style="color:#555">Use the arrow keys to browse the strip.</p>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/scroll-region-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Mouse-only strip</title>
<style>
  body { font-family: sans-serif; margin: 16px; }
  h1 { font-size: 18px; }
  #strip { display: flex; gap: 12px; overflow-x: auto; padding: 8px 4px; max-width: 420px; }
  .card { flex: 0 0 180px; height: 100px; border: 1px solid #ccc; border-radius: 8px; padding: 12px; }
</style>
</head>
<body>
<h1>Team courses</h1>
<div id="strip">
  <div class="card">Accessibility basics</div>
  <div class="card">CSS layout deep-dive</div>
  <div class="card">Writing for interfaces</div>
  <div class="card">Performance profiling</div>
</div>
<p id="strip-hint" style="color:#555">Use the arrow keys to browse the strip.</p>
</body>
</html>
```

The baseline is an unnamed `role`-less scroller: assistive tech cannot identify it, and its keyboard operability depends on the engine (current Chromium happens to focus scroll containers; Firefox and Safari historically do not).

## Verification script

Extract to `.tmp/verify_scroll_region.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_scroll_region.js .tmp/scroll-region.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_scroll_region.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage({ viewport: { width: 480, height: 400 } });
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Tab reaches the scroller and it is named
  await page.keyboard.press('Tab');
  const state = await page.evaluate(() => {
    const el = document.activeElement;
    return {
      focusedId: el.id || '',
      tag: el.tagName,
      role: el.getAttribute('role') || '',
      label: el.getAttribute('aria-label') || '',
      outline: el === document.body ? 'n/a' : getComputedStyle(el).outlineStyle,
      scrollLeft: el.id === 'strip' ? el.scrollLeft : -1,
      scrollWidth: el.id === 'strip' ? el.scrollWidth : -1,
      clientWidth: el.id === 'strip' ? el.clientWidth : -1,
      pageOverflow: document.documentElement.scrollWidth > window.innerWidth + 1,
    };
  });
  expect('Tab reaches the scroller', state.focusedId, state.focusedId === 'strip');
  expect('region exposes role="region"', state.role, state.role === 'region');
  expect('region has a non-empty accessible name (aria-label)', state.label, state.label.length > 0);
  expect('focused scroller keeps a visible outline (not none)', state.outline, state.outline !== 'none');
  expect('content actually overflows the scroller (a real scroll region)', [state.scrollWidth, state.clientWidth],
    state.scrollWidth > state.clientWidth);

  // Arrow keys scroll the focused region
  await page.keyboard.press('ArrowRight');
  await page.waitForTimeout(150);
  const afterRight = await page.evaluate(() => document.getElementById('strip').scrollLeft);
  expect(`ArrowRight scrolls the region (scrollLeft ${state.scrollLeft} -> ${afterRight})`, afterRight,
    afterRight > state.scrollLeft);
  await page.keyboard.press('ArrowLeft');
  await page.waitForTimeout(150);
  const afterLeft = await page.evaluate(() => document.getElementById('strip').scrollLeft);
  expect(`ArrowLeft scrolls back (scrollLeft ${afterRight} -> ${afterLeft})`, afterLeft,
    afterLeft < afterRight);
  expect('page itself has no horizontal overflow', state.pageOverflow, state.pageOverflow === false);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_scroll_region.js .tmp/scroll-region-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_scroll_region.js .tmp/scroll-region.html        # corrected: expect exit 0
```

The baseline must fail the naming assertions (no `role="region"`, no `aria-label`); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

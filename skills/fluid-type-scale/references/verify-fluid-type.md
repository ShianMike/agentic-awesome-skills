# Verify a fluid type scale in a real browser

This reference contains a corrected fixture page, a fixed-px baseline, and a Playwright script that measures computed font sizes at five viewport widths. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/fluid-type.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Fluid type scale</title>
<style>
  body {
    font-family: sans-serif;
    margin: 24px;
    font-size: clamp(1rem, 0.9rem + 0.3vw, 1.125rem);
    line-height: 1.5;
  }
  h1 {
    font-size: clamp(1.5rem, 0.9rem + 2vw, 2.5rem);
    line-height: 1.2;
    margin: 0 0 12px;
  }
  p { max-width: 65ch; margin: 0; }
</style>
</head>
<body>
<main>
  <h1 id="headline">Ship faster with fewer regressions</h1>
  <p id="lede">Every release runs the same checks locally before the pull request opens, so review starts from evidence.</p>
</main>
</body>
</html>
```

The h1 spans 24–40px between 320px and 1920px; the body text spans 16–18px and never falls below 16px.

## Naive baseline page (fails)

Extract to `.tmp/fluid-type-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Fixed type sizes</title>
<style>
  body { font-family: sans-serif; margin: 24px; font-size: 16px; line-height: 1.5; }
  h1 { font-size: 32px; line-height: 1.2; margin: 0 0 12px; }
  p { max-width: 65ch; margin: 0; }
</style>
</head>
<body>
<main>
  <h1 id="headline">Ship faster with fewer regressions</h1>
  <p id="lede">Every release runs the same checks locally before the pull request opens, so review starts from evidence.</p>
</main>
</body>
</html>
```

The baseline uses one fixed size per element at every width, so nothing adapts between viewports.

## Verification script

Extract to `.tmp/verify_fluid_type.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_fluid_type.js .tmp/fluid-type.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

const WIDTHS = [320, 375, 768, 1280, 1920];

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_fluid_type.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  const samples = {};
  for (const width of WIDTHS) {
    await page.setViewportSize({ width, height: 800 });
    samples[width] = await page.evaluate(() => ({
      h1: parseFloat(getComputedStyle(document.getElementById('headline')).fontSize),
      body: parseFloat(getComputedStyle(document.getElementById('lede')).fontSize),
    }));
  }
  console.log('measured sizes:', JSON.stringify(samples));

  const h1Sizes = WIDTHS.map((w) => samples[w].h1);
  const bodySizes = WIDTHS.map((w) => samples[w].body);

  // Monotonic non-decreasing across the range
  const monotonic = (arr) => arr.every((v, i) => i === 0 || v >= arr[i - 1] - 0.01);
  expect('h1 size never decreases as the viewport grows', h1Sizes, monotonic(h1Sizes));
  expect('body size never decreases as the viewport grows', bodySizes, monotonic(bodySizes));

  // Declared bounds hold
  expect('h1 stays within 24-40px at every width', h1Sizes,
    h1Sizes.every((v) => v >= 24 - 0.01 && v <= 40 + 0.01));
  expect('body stays within 16-18px at every width', bodySizes,
    bodySizes.every((v) => v >= 16 - 0.01 && v <= 18 + 0.01));

  // Readability floor and actual fluidity
  expect('body text is never smaller than 16px', bodySizes, bodySizes.every((v) => v >= 16 - 0.01));
  const adapts = h1Sizes[0] < h1Sizes[WIDTHS.length - 1] - 0.5;
  expect(`h1 adapts between widths (320px: ${h1Sizes[0]}px, 1920px: ${h1Sizes[WIDTHS.length - 1]}px)`,
    [h1Sizes[0], h1Sizes[WIDTHS.length - 1]], adapts);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_fluid_type.js .tmp/fluid-type-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_fluid_type.js .tmp/fluid-type.html         # corrected: expect exit 0
```

The baseline must fail the adaptation assertion (its h1 is 32px at every width); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

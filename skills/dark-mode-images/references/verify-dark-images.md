# Verify per-scheme image selection in a real browser

This reference contains a corrected fixture page, a single-asset baseline, two SVG variant files, and a Playwright script that emulates both OS color schemes and measures which source the browser loads. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

Extract the SVG variants first, with the file names shown:

- the `svg` block at index 0 → `.tmp/chart-light.svg`
- the `svg` block at index 1 → `.tmp/chart-dark.svg`

Then extract the `html` blocks (index 0 → `.tmp/chart-switch.html`, index 1 → `.tmp/chart-switch-broken.html`) and the `javascript` block (index 0 → `.tmp/verify_dark_images.js`). All four extracted files must sit in the same directory (the `.tmp/` of the worktree).

## Light variant image

Extract to `.tmp/chart-light.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="320" height="180" viewBox="0 0 320 180">
  <rect width="320" height="180" fill="#ffffff"/>
  <circle cx="70" cy="90" r="28" fill="#1a1a1a"/>
  <text x="115" y="96" fill="#1a1a1a" font-size="17" font-family="sans-serif">clients &#8594; edge</text>
</svg>
```

## Dark variant image

Extract to `.tmp/chart-dark.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="320" height="180" viewBox="0 0 320 180">
  <rect width="320" height="180" fill="#111111"/>
  <circle cx="70" cy="90" r="28" fill="#f0f0f0"/>
  <text x="115" y="96" fill="#f0f0f0" font-size="17" font-family="sans-serif">clients &#8594; edge</text>
</svg>
```

## Corrected fixture page (passes)

Extract to `.tmp/chart-switch.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Per-scheme images</title>
<style>
  body { font-family: sans-serif; margin: 24px; background: #ffffff; color: #1a1a1a; }
  img { display: block; }
  @media (prefers-color-scheme: dark) {
    body { background: #14141a; color: #f0f0f2; }
  }
</style>
</head>
<body>
<h1>Deployment overview</h1>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-dark.svg">
  <img id="diagram" alt="Diagram: clients reach the edge service, which calls the core API"
       width="320" height="180" src="chart-light.svg">
</picture>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/chart-switch-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Single-asset image</title>
<style>
  body { font-family: sans-serif; margin: 24px; background: #ffffff; color: #1a1a1a; }
  img { display: block; }
  @media (prefers-color-scheme: dark) {
    body { background: #14141a; color: #f0f0f2; }
  }
</style>
</head>
<body>
<h1>Deployment overview</h1>
<img id="diagram" alt="Diagram: clients reach the edge service, which calls the core API"
     width="320" height="180" src="chart-light.svg">
</body>
</html>
```

The baseline ships only the light variant: in dark mode the diagram renders as a white rectangle in the dark page (and a light-stroked logo variant would vanish entirely).

## Verification script

Extract to `.tmp/verify_dark_images.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_dark_images.js .tmp/chart-switch.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function schemeState(page, scheme, fixture) {
  await page.emulateMedia({ colorScheme: scheme });
  await page.goto('file://' + path.resolve(fixture));
  await page.waitForTimeout(200);
  return page.evaluate(() => {
    const img = document.getElementById('diagram');
    const box = img.getBoundingClientRect();
    return {
      selected: (img.currentSrc || '').split('/').pop(),
      rendered: img.complete && img.naturalWidth > 0,
      width: box.width,
      height: box.height,
      bodyDark: getComputedStyle(document.body).backgroundColor,
    };
  });
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_dark_images.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  const light = await schemeState(page, 'light', fixture);
  expect('light scheme: browser selects chart-light.svg', light.selected, light.selected === 'chart-light.svg');
  expect('light scheme: image renders at its intrinsic size',
    [light.rendered, light.width, light.height],
    light.rendered === true && Math.round(light.width) === 320 && Math.round(light.height) === 180);

  const dark = await schemeState(page, 'dark', fixture);
  expect('dark scheme: page surface is actually dark (emulation sanity check)',
    dark.bodyDark, dark.bodyDark === 'rgb(20, 20, 26)');
  expect('dark scheme: browser selects chart-dark.svg', dark.selected, dark.selected === 'chart-dark.svg');
  expect('dark scheme: image still renders',
    [dark.rendered, dark.width, dark.height],
    dark.rendered === true && Math.round(dark.width) === 320 && Math.round(dark.height) === 180);

  expect('layout does not shift between schemes (same box)',
    [Math.round(light.width), Math.round(dark.width)],
    Math.abs(light.width - dark.width) < 0.5 && Math.abs(light.height - dark.height) < 0.5);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

The script reloads the fixture under each emulated scheme, because `<picture>` re-evaluates its sources on load; a same-document `prefers-color-scheme` change also re-selects in Chromium, but load-time selection is the portable behavior worth pinning.

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_dark_images.js .tmp/chart-switch-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_dark_images.js .tmp/chart-switch.html        # corrected: expect exit 0
```

The baseline must fail the dark-scheme selection assertion (it never loads `chart-dark.svg`); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

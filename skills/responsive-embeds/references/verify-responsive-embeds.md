# Verify responsive embeds at mobile and desktop widths

This reference contains a corrected fixture page, a fixed-width baseline, and a Playwright script that measures the embed box at 375px and 1280px. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/embeds.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Responsive embeds</title>
<style>
  body { font-family: sans-serif; margin: 0; }
  main { padding: 16px; }
  .embed-wrap { width: 100%; max-width: 720px; aspect-ratio: 16 / 9; }
  .embed-wrap iframe { display: block; width: 100%; height: 100%; border: 0; }
</style>
</head>
<body>
<main>
  <h1>Release video</h1>
  <div class="embed-wrap" id="wrap">
    <iframe id="player" title="Version 3.2 release walkthrough" src="about:blank"></iframe>
  </div>
  <p id="after">Text after the embed.</p>
</main>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/embeds-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Fixed embed</title>
<style>
  body { font-family: sans-serif; margin: 0; }
  main { padding: 16px; }
  iframe { border: 0; }
</style>
</head>
<body>
<main>
  <h1>Release video</h1>
  <iframe id="player" title="Version 3.2 release walkthrough" src="about:blank" width="560" height="315"></iframe>
  <p id="after">Text after the embed.</p>
</main>
</body>
</html>
```

The baseline keeps the provider's fixed 560px width: on a 375px viewport the frame is wider than the screen and the page itself scrolls sideways.

## Verification script

Extract to `.tmp/verify_embeds.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_embeds.js .tmp/embeds.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_embeds.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Mobile: embed fits, no page overflow, aspect ratio holds
  await page.setViewportSize({ width: 375, height: 800 });
  const mobile = await page.evaluate(() => {
    const iframe = document.getElementById('player');
    const rect = iframe.getBoundingClientRect();
    return {
      width: rect.width,
      height: rect.height,
      ratio: rect.width / rect.height,
      scrollWidth: document.documentElement.scrollWidth,
      innerWidth: window.innerWidth,
      title: iframe.getAttribute('title') || '',
    };
  });
  expect('375px: no horizontal overflow on the page', [mobile.scrollWidth, mobile.innerWidth],
    mobile.scrollWidth <= mobile.innerWidth + 1);
  expect('375px: embed fills the content width', Math.round(mobile.width),
    Math.abs(mobile.width - (375 - 32)) <= 1);
  expect('375px: box height follows the 16:9 ratio', mobile.ratio.toFixed(2),
    Math.abs(mobile.ratio - 16 / 9) < 0.05);
  expect('frame exposes an accessible name (title)', mobile.title, mobile.title.length > 0);

  // Stability across frame load: container height must not change
  const before = await page.evaluate(() => document.getElementById('player').getBoundingClientRect().height);
  await page.evaluate(() => {
    const frame = document.getElementById('player');
    frame.src = 'about:blank?loaded=1';
  });
  await page.waitForTimeout(200);
  const after = await page.evaluate(() => document.getElementById('player').getBoundingClientRect().height);
  expect('loading frame content does not change the box height', [before, after],
    Math.abs(before - after) <= 0.5);

  // Desktop: max-width cap and ratio hold
  await page.setViewportSize({ width: 1280, height: 800 });
  const desktop = await page.evaluate(() => {
    const rect = document.getElementById('player').getBoundingClientRect();
    return { width: rect.width, ratio: rect.width / rect.height };
  });
  expect('1280px: embed caps at 720px', Math.round(desktop.width), Math.abs(desktop.width - 720) <= 1);
  expect('1280px: 16:9 ratio holds at the cap', desktop.ratio.toFixed(2),
    Math.abs(desktop.ratio - 16 / 9) < 0.05);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_embeds.js .tmp/embeds-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_embeds.js .tmp/embeds.html        # corrected: expect exit 0
```

The baseline must fail the overflow and width-fit assertions at 375px; the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

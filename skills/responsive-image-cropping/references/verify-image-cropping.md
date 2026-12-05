# Verify that a hero crop keeps its subject at every width

This reference contains a corrected fixture page, a center-crop baseline, and a Playwright script that screenshots the rendered hero at 375px and 1280px and counts the subject's pixels in the frame. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/hero-crop.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Hero crop with positioned subject</title>
<style>
  body { font-family: sans-serif; margin: 0; }
  h1 { font-size: 18px; margin: 12px; }
  .hero { width: 100%; height: 300px; overflow: hidden; }
  .hero img { width: 100%; height: 100%; object-fit: cover; object-position: 12% 50%; display: block; }
  @media (min-width: 720px) {
    .hero { height: 400px; }
  }
</style>
</head>
<body>
<h1>Team offsite 2026</h1>
<div class="hero" id="hero-box">
  <img id="hero-img" alt="Team standing on the office steps" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='1200' height='600'%3E%3Crect width='1200' height='600' fill='%23e0e0e0'/%3E%3Ccircle cx='100' cy='300' r='60' fill='%23c02020'/%3E%3C/svg%3E">
</div>
<p id="note">Subject marker sits at x=100 in a 1200px-wide source.</p>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/hero-crop-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Center-cropped hero</title>
<style>
  body { font-family: sans-serif; margin: 0; }
  h1 { font-size: 18px; margin: 12px; }
  .hero { width: 100%; height: 300px; overflow: hidden; }
  .hero img { width: 100%; height: 100%; object-fit: cover; display: block; }
  @media (min-width: 720px) {
    .hero { height: 400px; }
  }
</style>
</head>
<body>
<h1>Team offsite 2026</h1>
<div class="hero" id="hero-box">
  <img id="hero-img" alt="Team standing on the office steps" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='1200' height='600'%3E%3Crect width='1200' height='600' fill='%23e0e0e0'/%3E%3Ccircle cx='100' cy='300' r='60' fill='%23c02020'/%3E%3C/svg%3E">
</div>
<p id="note">Subject marker sits at x=100 in a 1200px-wide source.</p>
</body>
</html>
```

The only difference is the missing `object-position: 12% 50%`: at 375px the `cover` scale is `max(375/1200, 300/600) = 0.5`, so the 600px-wide crop window centers on source x 225–975 and the subject at x=100 (r=60) is entirely outside the frame. At 12% the window starts at x≈54 and the subject is in frame.

## Verification script

Extract to `.tmp/verify_crop.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_crop.js .tmp/hero-crop.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function subjectPixels(page, selector) {
  const shot = await page.locator(selector).screenshot();
  const dataUrl = 'data:image/png;base64,' + shot.toString('base64');
  return page.evaluate(async (url) => {
    const img = new Image();
    img.src = url;
    await new Promise((resolve) => { img.onload = resolve; });
    const canvas = document.createElement('canvas');
    canvas.width = img.width;
    canvas.height = img.height;
    const ctx = canvas.getContext('2d');
    ctx.drawImage(img, 0, 0);
    const data = ctx.getImageData(0, 0, canvas.width, canvas.height).data;
    let count = 0;
    for (let i = 0; i < data.length; i += 4) {
      if (data[i] > 170 && data[i + 1] < 100 && data[i + 2] < 100) count += 1;
    }
    return count;
  }, dataUrl);
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_crop.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };
  const MIN_SUBJECT_PIXELS = 500;

  // Mobile: subject must be in the rendered frame
  await page.setViewportSize({ width: 375, height: 800 });
  const mobileBox = await page.locator('#hero-box').boundingBox();
  const mobileOverflow = await page.evaluate(() => document.documentElement.scrollWidth > window.innerWidth + 1);
  const mobilePixels = await subjectPixels(page, '#hero-box');
  expect('375px: hero fills the viewport width without overflow', [mobileBox.width, mobileOverflow],
    mobileBox.width === 375 && mobileOverflow === false);
  expect(`375px: subject is visible in the crop (${mobilePixels} px)`, mobilePixels,
    mobilePixels >= MIN_SUBJECT_PIXELS);

  // Desktop: subject must still be in the rendered frame
  await page.setViewportSize({ width: 1280, height: 800 });
  const desktopBox = await page.locator('#hero-box').boundingBox();
  const desktopPixels = await subjectPixels(page, '#hero-box');
  expect('1280px: hero box is 400px tall at the desktop breakpoint', desktopBox,
    desktopBox.height === 400 && desktopBox.width === 1280);
  expect(`1280px: subject is visible in the crop (${desktopPixels} px)`, desktopPixels,
    desktopPixels >= MIN_SUBJECT_PIXELS);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

The subject counter samples the rendered screenshot in a canvas and counts pixels near the subject marker's color, so it measures what the user actually sees rather than the CSS declaration.

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_crop.js .tmp/hero-crop-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_crop.js .tmp/hero-crop.html         # corrected: expect exit 0
```

The baseline must fail the 375px subject-visibility check (the subject is cropped out); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

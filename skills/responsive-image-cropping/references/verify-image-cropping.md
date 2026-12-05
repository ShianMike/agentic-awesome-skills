# Verify that a hero crop keeps its subject at mobile and desktop widths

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
  .hero img { width: 100%; height: 100%; object-fit: cover; object-position: 8% 50%; display: block; }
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

At 375px the `cover` scale is `max(375/1200, 300/600) = 0.5`. The scaled image is 600px wide, leaving 225px to crop. The baseline's centered window covers source x=225 to x=975, so the subject at x=100 (r=60) is entirely outside the frame. With `object-position: 8% 50%`, the horizontal offset is 18 rendered pixels. The subject's center is at x=32 with a radius of 30px, leaving 2px clear at the left edge.

## Verification script

Extract to `.tmp/verify_crop.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_crop.js .tmp/hero-crop.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function measureSubject(page, selector) {
  const shot = await page.locator(selector).screenshot({ scale: 'css' });
  const dataUrl = 'data:image/png;base64,' + shot.toString('base64');
  return page.evaluate(async (url) => {
    const img = new Image();
    img.src = url;
    await img.decode();
    const canvas = document.createElement('canvas');
    canvas.width = img.width;
    canvas.height = img.height;
    const ctx = canvas.getContext('2d');
    ctx.drawImage(img, 0, 0);
    const data = ctx.getImageData(0, 0, canvas.width, canvas.height).data;
    let pixels = 0;
    let touchesEdge = false;
    for (let y = 0; y < canvas.height; y += 1) {
      for (let x = 0; x < canvas.width; x += 1) {
        const i = (y * canvas.width + x) * 4;
        if (data[i] <= 170 || data[i + 1] >= 100 || data[i + 2] >= 100) continue;
        pixels += 1;
        if (x === 0 || y === 0 || x === canvas.width - 1 || y === canvas.height - 1) {
          touchesEdge = true;
        }
      }
    }
    return { pixels, touchesEdge };
  }, dataUrl);
}

function subjectFits(box, subject) {
  const scale = Math.max(box.width / 1200, box.height / 600);
  const circleArea = Math.PI * (60 * scale) ** 2;
  return subject.pixels >= circleArea * 0.95 && !subject.touchesEdge;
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
  // Mobile: keep the full marker in the rendered frame
  await page.setViewportSize({ width: 375, height: 800 });
  const mobileBox = await page.locator('#hero-box').boundingBox();
  const mobileOverflow = await page.evaluate(() => document.documentElement.scrollWidth > window.innerWidth + 1);
  const mobileSubject = await measureSubject(page, '#hero-box');
  expect('375px: hero fills the viewport width without overflow', [mobileBox.width, mobileOverflow],
    mobileBox.width === 375 && mobileOverflow === false);
  expect(`375px: full marker fits within the crop (${mobileSubject.pixels} px)`, mobileSubject,
    subjectFits(mobileBox, mobileSubject));

  // Desktop: subject must still be in the rendered frame
  await page.setViewportSize({ width: 1280, height: 800 });
  const desktopBox = await page.locator('#hero-box').boundingBox();
  const desktopSubject = await measureSubject(page, '#hero-box');
  expect('1280px: hero box is 400px tall at the desktop breakpoint', desktopBox,
    desktopBox.height === 400 && desktopBox.width === 1280);
  expect(`1280px: full marker fits within the crop (${desktopSubject.pixels} px)`, desktopSubject,
    subjectFits(desktopBox, desktopSubject));

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

The script counts marker-colored pixels in the rendered screenshot. It requires at least 95% of the expected scaled circle area to allow for antialiasing, and checks that no counted pixels touch a frame edge. This rejects a partial crop even when much of the marker is still visible.

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_crop.js .tmp/hero-crop-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_crop.js .tmp/hero-crop.html         # corrected: expect exit 0
```

The baseline must fail the 375px marker fit check because the subject is cropped out. The corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

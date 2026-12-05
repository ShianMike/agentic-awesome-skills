# Verify gesture alternative controls in a real browser

This reference contains a corrected fixture page, a swipe-only baseline, and a Playwright script that drags a card strip with the mouse and then drives the button and keyboard alternatives. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/gestures.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Strip with gesture and button paths</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  #strip { display: flex; gap: 12px; overflow-x: auto; overscroll-behavior: contain; padding: 8px 4px; max-width: 420px; scroll-behavior: smooth; }
  .card { flex: 0 0 180px; height: 100px; border: 1px solid #ccc; border-radius: 8px; padding: 12px; }
  .controls { margin-top: 12px; display: flex; gap: 10px; }
  button { font: inherit; padding: 6px 12px; }
</style>
</head>
<body>
<h1>Featured courses</h1>
<div id="strip">
  <div class="card">Accessibility basics</div>
  <div class="card">CSS layout deep-dive</div>
  <div class="card">Writing for interfaces</div>
  <div class="card">Performance profiling</div>
</div>
<div class="controls">
  <button type="button" id="prev">Previous</button>
  <button type="button" id="next">Next</button>
</div>
<script>
  const strip = document.getElementById('strip');
  const step = () => strip.querySelector('.card').getBoundingClientRect().width + 12;
  document.getElementById('next').addEventListener('click', () => {
    strip.scrollLeft += step();
  });
  document.getElementById('prev').addEventListener('click', () => {
    strip.scrollLeft -= step();
  });
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/gestures-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Swipe-only strip</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  #strip { display: flex; gap: 12px; overflow-x: auto; padding: 8px 4px; max-width: 420px; }
  .card { flex: 0 0 180px; height: 100px; border: 1px solid #ccc; border-radius: 8px; padding: 12px; }
</style>
</head>
<body>
<h1>Featured courses</h1>
<div id="strip">
  <div class="card">Accessibility basics</div>
  <div class="card">CSS layout deep-dive</div>
  <div class="card">Writing for interfaces</div>
  <div class="card">Performance profiling</div>
</div>
</body>
</html>
```

The baseline offers the gesture alone: no buttons, no keyboard path beyond whatever the engine happens to give a bare scroller.

## Verification script

Extract to `.tmp/verify_gestures.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_gestures.js .tmp/gestures.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_gestures.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage({ viewport: { width: 480, height: 400 } });
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  const scrollLeft = () => page.evaluate(() => document.getElementById('strip').scrollLeft);

  // Gesture path: a horizontal swipe (trackpad-style wheel with deltaX) moves the strip
  const strip = page.locator('#strip');
  const beforeSwipe = await scrollLeft();
  await strip.hover();
  await page.mouse.wheel(400, 0);
  await page.waitForTimeout(300);
  const afterSwipe = await scrollLeft();
  expect(`the horizontal swipe moves the strip (${Math.round(beforeSwipe)} -> ${Math.round(afterSwipe)})`,
    afterSwipe, afterSwipe !== beforeSwipe);

  // Reset, then button path
  await page.evaluate(() => { document.getElementById('strip').scrollLeft = 0; });
  const nextButton = page.locator('#next');
  if (await nextButton.count() === 0) {
    expect('a visible Next button exists', 'no-button', false);
    expect('a visible Previous button exists', 'no-button', false);
    expect('Enter on the focused Next button scrolls the strip', 'no-button', false);
    expect('button and gesture reach the same mechanism (scrollLeft changes)', 'no-button', false);
  } else {
    await nextButton.click();
    await page.waitForTimeout(350);
    const afterNext = await scrollLeft();
    expect('the visible Next button scrolls the strip', afterNext, afterNext > 0);

    const prevButton = page.locator('#prev');
    expect('a visible Previous button exists', await prevButton.count(),
      (await prevButton.count()) > 0);
    await prevButton.click();
    await page.waitForTimeout(350);
    expect('the Previous button scrolls back', await scrollLeft(), (await scrollLeft()) < afterNext);

    // Keyboard path: focus the button and press Enter
    await page.evaluate(() => { document.getElementById('strip').scrollLeft = 0; });
    await nextButton.focus();
    await page.keyboard.press('Enter');
    await page.waitForTimeout(350);
    const afterEnter = await scrollLeft();
    expect('Enter on the focused Next button scrolls the strip', afterEnter, afterEnter > 0);
    expect('button and gesture reach the same mechanism (scrollLeft changes)', afterEnter,
      afterEnter > 0);
  }

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_gestures.js .tmp/gestures-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_gestures.js .tmp/gestures.html        # corrected: expect exit 0
```

The baseline must fail the button and keyboard assertions (its swipe is the only path); the corrected page must pass every check. Playwright drives the swipe as a horizontal wheel event (what a trackpad swipe produces); real touch-drag physics are not simulated (see the skill's Limitations). If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

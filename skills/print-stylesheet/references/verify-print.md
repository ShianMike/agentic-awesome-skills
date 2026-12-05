# Verify a print stylesheet in a real browser

This reference contains a corrected fixture page, a screen-only baseline, and a Playwright script that emulates print media and measures the print output. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/print.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Help article with print styles</title>
<style>
  body { font-family: sans-serif; margin: 0; background: #f7f7f7; color: #1a1a1a; }
  nav { background: #345; color: #fff; padding: 12px 24px; }
  main { max-width: 640px; margin: 0 auto; padding: 24px; background: #fff; }
  h2 { font-size: 18px; margin-top: 24px; }
  @media print {
    nav, .share { display: none; }
    body { background: transparent; color: #000; }
    main { max-width: none; width: 100%; margin: 0; padding: 0; background: transparent; }
    a[href^="http"]::after { content: " (" attr(href) ")"; font-size: 12px; color: #444; }
    h2 { break-after: avoid; }
    tr, img { break-inside: avoid; }
  }
</style>
</head>
<body>
<nav>Site navigation: Home | Articles | Contact</nav>
<main>
  <h1>Refund policy</h1>
  <p>Refunds are processed within 14 days. See the <a href="https://example.com/refund-details">refund details</a> page for exceptions.</p>
  <h2>Non-refundable items</h2>
  <p>Gift cards and finalized custom orders cannot be refunded.</p>
  <p class="share"><button type="button">Share</button> <button type="button">Print</button></p>
</main>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/print-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Help article without print styles</title>
<style>
  body { font-family: sans-serif; margin: 0; background: #f7f7f7; color: #1a1a1a; }
  nav { background: #345; color: #fff; padding: 12px 24px; }
  main { max-width: 640px; margin: 0 auto; padding: 24px; background: #fff; }
  h2 { font-size: 18px; margin-top: 24px; }
</style>
</head>
<body>
<nav>Site navigation: Home | Articles | Contact</nav>
<main>
  <h1>Refund policy</h1>
  <p>Refunds are processed within 14 days. See the <a href="https://example.com/refund-details">refund details</a> page for exceptions.</p>
  <h2>Non-refundable items</h2>
  <p>Gift cards and finalized custom orders cannot be refunded.</p>
  <p class="share"><button type="button">Share</button> <button type="button">Print</button></p>
</main>
</body>
</html>
```

The baseline has no print block: printing yields the nav bar, the share buttons, and links whose destinations are lost.

## Verification script

Extract to `.tmp/verify_print.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_print.js .tmp/print.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function measure(page) {
  return page.evaluate(() => {
    const nav = document.querySelector('nav');
    const share = document.querySelector('.share');
    const main = document.querySelector('main');
    const link = document.querySelector('a[href^="http"]');
    const h2 = document.querySelector('h2');
    return {
      navDisplayed: getComputedStyle(nav).display !== 'none',
      shareDisplayed: getComputedStyle(share).display !== 'none',
      mainWidth: main.getBoundingClientRect().width,
      bodyBackground: getComputedStyle(document.body).backgroundColor,
      bodyColor: getComputedStyle(document.body).color,
      linkAfterContent: getComputedStyle(link, '::after').content,
      h2BreakAfter: getComputedStyle(h2).breakAfter,
    };
  });
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_print.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage({ viewport: { width: 1280, height: 800 } });
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Screen media must be unchanged
  const screen = await measure(page);
  expect('screen: navigation is displayed', screen.navDisplayed, screen.navDisplayed === true);
  expect('screen: main column keeps its reading width', Math.round(screen.mainWidth),
    screen.mainWidth > 600 && screen.mainWidth < 740);

  // Print media
  await page.emulateMedia({ media: 'print' });
  const print = await measure(page);
  expect('print: navigation is hidden', print.navDisplayed, print.navDisplayed === false);
  expect('print: share buttons are hidden', print.shareDisplayed, print.shareDisplayed === false);
  expect('print: content fills the page width (no 640px column)', Math.round(print.mainWidth),
    print.mainWidth > 900);
  expect('print: body prints transparent background', print.bodyBackground,
    print.bodyBackground === 'rgba(0, 0, 0, 0)' || print.bodyBackground === 'transparent');
  expect('print: body text prints near-black', print.bodyColor,
    print.bodyColor === 'rgb(0, 0, 0)');
  expect('print: external links append their URL', print.linkAfterContent,
    /example\.com/.test(print.linkAfterContent));
  expect('print: headings avoid breaking after', print.h2BreakAfter,
    print.h2BreakAfter === 'avoid');

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_print.js .tmp/print-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_print.js .tmp/print.html        # corrected: expect exit 0
```

The baseline must fail every print assertion (its nav, share buttons, column, and links print unchanged); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

# Verify aria-current page marking in a real browser

This reference contains a corrected fixture page, a color-only baseline, and a Playwright script that measures the current-page marking. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/aria-current.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Nav with aria-current</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  nav a { color: #345; margin-inline-end: 16px; text-decoration: none; }
  nav a[aria-current="page"] { color: #123; font-weight: 700; text-decoration: underline; }
</style>
</head>
<body>
<nav aria-label="Docs sections">
  <a href="/getting-started">Getting started</a>
  <a href="/components" aria-current="page">Components</a>
  <a href="/api">API reference</a>
</nav>
<main>
  <h1>Components</h1>
  <p>Current section content.</p>
</main>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/aria-current-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Nav with color-only active state</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  nav a { color: #345; margin-inline-end: 16px; text-decoration: none; }
  nav a.active { color: #123; }
</style>
</head>
<body>
<nav aria-label="Docs sections">
  <a href="/getting-started">Getting started</a>
  <a href="/components" class="active">Components</a>
  <a href="/api">API reference</a>
</nav>
<main>
  <h1>Components</h1>
  <p>Current section content.</p>
</main>
</body>
</html>
```

The baseline marks the current page with a class and a darker color only: to a screen reader, and to anyone who cannot distinguish the hues, all three links are identical.

## Verification script

Extract to `.tmp/verify_aria_current.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_aria_current.js .tmp/aria-current.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_aria_current.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  const nav = await page.evaluate(() => {
    const links = Array.from(document.querySelectorAll('nav a'));
    return links.map((link) => ({
      text: link.textContent.trim(),
      href: link.getAttribute('href') || '',
      ariaCurrent: link.getAttribute('aria-current'),
      fontWeight: parseInt(getComputedStyle(link).fontWeight, 10),
      textDecoration: getComputedStyle(link).textDecorationLine,
    }));
  });

  const current = nav.filter((l) => l.ariaCurrent === 'page');
  const others = nav.filter((l) => l.ariaCurrent !== 'page');

  expect('exactly one link carries aria-current="page"', current.length, current.length === 1);
  expect('the current page is "Components"', current.length === 1 ? current[0].text : 'none',
    current.length === 1 && current[0].text === 'Components');
  expect('the current link keeps its href', current.length === 1 ? current[0].href : 'none',
    current.length === 1 && current[0].href.length > 0);
  expect('no other link carries any aria-current value',
    others.map((l) => l.ariaCurrent), others.every((l) => l.ariaCurrent === null));
  expect('current link is visually distinct beyond color (bolder weight)',
    current.length === 1 ? [current[0].fontWeight, others.map((o) => o.fontWeight)] : 'none',
    current.length === 1 && current[0].fontWeight > Math.max(...others.map((o) => o.fontWeight)));
  expect('current link is visually distinct beyond color (underline)',
    current.length === 1 ? current[0].textDecoration : 'none',
    current.length === 1 && current[0].textDecoration.includes('underline'));

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_aria_current.js .tmp/aria-current-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_aria_current.js .tmp/aria-current.html         # corrected: expect exit 0
```

The baseline must fail the aria-current assertions (no link is marked, so screen readers hear three identical links); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

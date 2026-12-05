# Verify hover-revealed actions work for keyboard and touch

This reference contains a corrected fixture page, a hover-only baseline, and a Playwright script that measures the actions' visibility under keyboard focus, mouse hover, and emulated `(hover: none)`. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/hover-actions.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>File list with reachable actions</title>
<style>
  body { font-family: sans-serif; margin: 16px; }
  ul.files { list-style: none; margin: 0; padding: 0; max-width: 480px; }
  ul.files li.row { display: flex; justify-content: space-between; align-items: center; gap: 12px; padding: 10px 8px; border-bottom: 1px solid #eee; }
  .name { font-weight: bold; }
  .actions { opacity: 0; display: flex; gap: 8px; }
  .actions a { color: #345; outline-offset: 2px; }
  li.row:hover .actions, li.row:focus-within .actions { opacity: 1; }
  @media (hover: none) {
    .actions { opacity: 1; }
  }
</style>
</head>
<body>
<ul class="files">
  <li class="row" id="row-1">
    <span class="name">Q3-report.pdf</span>
    <span class="actions" id="actions-1">
      <a href="#rename">Rename</a>
      <a href="#delete">Delete</a>
    </span>
  </li>
  <li class="row" id="row-2">
    <span class="name">Budget.xlsx</span>
    <span class="actions" id="actions-2">
      <a href="#rename">Rename</a>
      <a href="#delete">Delete</a>
    </span>
  </li>
</ul>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/hover-actions-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>File list with hover-only actions</title>
<style>
  body { font-family: sans-serif; margin: 16px; }
  ul.files { list-style: none; margin: 0; padding: 0; max-width: 480px; }
  ul.files li.row { display: flex; justify-content: space-between; align-items: center; gap: 12px; padding: 10px 8px; border-bottom: 1px solid #eee; }
  .name { font-weight: bold; }
  .actions { opacity: 0; display: flex; gap: 8px; }
  .actions a { color: #345; }
  li.row:hover .actions { opacity: 1; }
</style>
</head>
<body>
<ul class="files">
  <li class="row" id="row-1">
    <span class="name">Q3-report.pdf</span>
    <span class="actions" id="actions-1">
      <a href="#rename">Rename</a>
      <a href="#delete">Delete</a>
    </span>
  </li>
  <li class="row" id="row-2">
    <span class="name">Budget.xlsx</span>
    <span class="actions" id="actions-2">
      <a href="#rename">Rename</a>
      <a href="#delete">Delete</a>
    </span>
  </li>
</ul>
</body>
</html>
```

The baseline reveals the actions on `:hover` alone: the links stay in the tab order while invisible, and touch devices never trigger the reveal.

## Verification script

Extract to `.tmp/verify_hover_actions.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_hover_actions.js .tmp/hover-actions.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function opacityOf(page, id) {
  return page.evaluate((actionsId) =>
    parseFloat(getComputedStyle(document.getElementById(actionsId)).opacity), id);
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_hover_actions.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Keyboard: Tab into the row's first action; it must be visible while focused
  await page.keyboard.press('Tab');
  const focused = await page.evaluate(() => {
    const el = document.activeElement;
    return el ? (el.textContent.trim() || el.tagName) : 'none';
  });
  const keyboardOpacity = await opacityOf(page, 'actions-1');
  const outline = await page.evaluate(() => getComputedStyle(document.activeElement).outlineStyle);
  expect('keyboard: Tab reaches the row action', focused, focused === 'Rename');
  expect(`keyboard: focused action is visible (opacity ${keyboardOpacity})`, keyboardOpacity,
    keyboardOpacity >= 0.9);
  expect('keyboard: focused action keeps a visible outline', outline, outline !== 'none');

  // Mouse: hover reveals the second row's actions
  await page.locator('#row-2').hover();
  const hoverOpacity = await opacityOf(page, 'actions-2');
  expect(`mouse: hover reveals the actions (opacity ${hoverOpacity})`, hoverOpacity,
    hoverOpacity >= 0.9);

  // Touch: in a touch-enabled context (hover: none) the actions are visible with no pointer
  const touchContext = await browser.newContext({ hasTouch: true, isMobile: true, viewport: { width: 390, height: 700 } });
  const touchPage = await touchContext.newPage();
  await touchPage.goto('file://' + path.resolve(fixture));
  const touchInfo = await touchPage.evaluate(() => ({
    opacity: parseFloat(getComputedStyle(document.getElementById('actions-1')).opacity),
    hoverCapable: window.matchMedia('(hover: hover)').matches,
  }));
  expect(`touch: actions visible in a (hover: none) context with no hover (opacity ${touchInfo.opacity})`,
    touchInfo, touchInfo.hoverCapable === false && touchInfo.opacity >= 0.9);
  await touchContext.close();

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_hover_actions.js .tmp/hover-actions-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_hover_actions.js .tmp/hover-actions.html          # corrected: expect exit 0
```

The baseline must fail the keyboard-visibility and touch-visibility assertions (hover alone passes); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

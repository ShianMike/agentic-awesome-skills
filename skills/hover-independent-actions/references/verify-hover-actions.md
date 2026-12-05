# Verify hover-revealed actions work for keyboard and touch

This reference contains a corrected fixture page, a hover-only baseline, and a Playwright script that checks visibility and activation under keyboard focus, mouse hover, and emulated touch-only and hybrid input. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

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
  @media (hover: none), (any-pointer: coarse) {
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

The baseline reveals the actions on `:hover` alone. The links stay in the tab order while invisible, and a touch user has no visible target before tapping.

## Verification script

Extract to `.tmp/verify_hover_actions.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_hover_actions.js .tmp/hover-actions.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const { pathToFileURL } = require('node:url');

function actionsState(page, id) {
  return page.evaluate((actionsId) => {
    const actions = document.getElementById(actionsId);
    const style = getComputedStyle(actions);
    return {
      visible: style.visibility === 'visible' && parseFloat(style.opacity) >= 0.9,
      opacity: style.opacity,
      hovered: actions.closest('.row').matches(':hover'),
      canHover: matchMedia('(hover: hover)').matches,
      cannotHover: matchMedia('(hover: none)').matches,
      hasCoarsePointer: matchMedia('(any-pointer: coarse)').matches,
    };
  }, id);
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_hover_actions.js <fixture.html>');
  const url = pathToFileURL(fixture).href;
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto(url);
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}${ok ? '' : ' ' + JSON.stringify(actual)}`);
    if (!ok) failures.push(name);
  };

  // Keyboard: Tab into the row's first action; it must be visible while focused
  await page.keyboard.press('Tab');
  const focus = await page.evaluate(() => {
    const el = document.activeElement;
    const { outlineStyle, outlineWidth, outlineColor } = getComputedStyle(el);
    const pixel = document.createElement('canvas').getContext('2d');
    pixel.fillStyle = outlineColor;
    pixel.fillRect(0, 0, 1, 1);
    return {
      onRename: el === document.querySelector('#actions-1 a[href="#rename"]'),
      outlineStyle, outlineWidth, outlineColor,
      outlineAlpha: pixel.getImageData(0, 0, 1, 1).data[3],
    };
  });
  const keyboard = await actionsState(page, 'actions-1');
  expect('keyboard: Tab reaches the row action', focus, focus.onRename);
  expect('keyboard: focus reveals the action without hover', keyboard, keyboard.visible && !keyboard.hovered);
  expect('keyboard: focused action has a nonzero, nontransparent outline', focus,
    focus.onRename && focus.outlineStyle !== 'none' && parseFloat(focus.outlineWidth) > 0 && focus.outlineAlpha > 0);

  // Mouse: hover reveals the second row's actions
  await page.locator('#row-2').hover();
  const mouse = await actionsState(page, 'actions-2');
  expect('mouse: hover reveals the actions', mouse, mouse.canHover && mouse.hovered && mouse.visible);

  // Touch-only: check visibility before tapping.
  const touchContext = await browser.newContext({ hasTouch: true, isMobile: true, viewport: { width: 390, height: 700 } });
  const touchPage = await touchContext.newPage();
  await touchPage.goto(url);
  const touch = await actionsState(touchPage, 'actions-1');
  expect('touch-only: actions are visible before a tap', touch, touch.cannotHover && !touch.hovered && touch.visible);
  await touchPage.locator('#actions-1 a[href="#rename"]').tap();
  const touchHash = await touchPage.evaluate(() => location.hash);
  expect('touch-only: a tap activates Rename', touchHash, touchHash === '#rename');
  await touchContext.close();
  await browser.close();

  // Chromium-only: a fine primary pointer with hover, plus a coarse pointer.
  const hybridBrowser = await chromium.launch({
    args: ['--blink-settings=availablePointerTypes=6,primaryPointerType=4,availableHoverTypes=3,primaryHoverType=2'],
  });
  const hybridPage = await hybridBrowser.newPage();
  await hybridPage.goto(url);
  const hybrid = await actionsState(hybridPage, 'actions-1');
  expect('hybrid: actions are visible with a hover-capable primary pointer and a coarse pointer',
    hybrid, hybrid.canHover && !hybrid.cannotHover && hybrid.hasCoarsePointer && !hybrid.hovered && hybrid.visible);
  const rename = hybridPage.locator('#actions-1 a[href="#rename"]');
  await rename.evaluate((link) => {
    link.addEventListener('pointerdown', (event) => { link.dataset.pointerType = event.pointerType; }, { once: true });
  });
  const box = await rename.boundingBox();
  const session = await hybridPage.context().newCDPSession(hybridPage);
  await session.send('Input.dispatchTouchEvent', {
    type: 'touchStart', touchPoints: [{ x: box.x + box.width / 2, y: box.y + box.height / 2 }],
  });
  await session.send('Input.dispatchTouchEvent', { type: 'touchEnd', touchPoints: [] });
  const pointerType = await rename.getAttribute('data-pointer-type');
  const hybridHash = await hybridPage.evaluate(() => location.hash);
  expect('hybrid: a touch input activates Rename', { pointerType, hybridHash },
    pointerType === 'touch' && hybridHash === '#rename');
  await hybridBrowser.close();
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

The baseline must fail the keyboard, touch-only, and hybrid reveal assertions. Mouse hover still works. The hybrid check requires Chromium to report both `(hover: hover)` and `(any-pointer: coarse)`. Record the hybrid case as unverified if the browser cannot reproduce that combination. The corrected page must pass every supported check.

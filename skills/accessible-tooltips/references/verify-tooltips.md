# Verify accessible tooltips in a real browser

This reference contains a corrected fixture page, a hover-only baseline, and a Playwright script that drives focus, hover, and Escape. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/tooltips.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Accessible tooltip</title>
<style>
  body { font-family: sans-serif; margin: 40px; }
  .tip-target { position: relative; display: inline-block; }
  button { font: inherit; padding: 6px 12px; border: 1px solid #999; background: #fff; }
  [role="tooltip"] {
    position: absolute;
    bottom: 130%;
    inset-inline-start: 0;
    background: #222;
    color: #fff;
    padding: 6px 10px;
    border-radius: 4px;
    font-size: 13px;
    white-space: nowrap;
  }
  [role="tooltip"][hidden] { display: none; }
</style>
</head>
<body>
<form>
  <label for="vat">VAT ID</label>
  <div class="tip-target">
    <input id="vat" name="vat" aria-describedby="vat-tip">
    <span role="tooltip" id="vat-tip" hidden>EU format, e.g. DE123456789.</span>
  </div>
  <p>
    <span class="tip-target">
      <button type="button" id="help" aria-describedby="help-tip">What is this?</button>
      <span role="tooltip" id="help-tip" hidden>Exports above the threshold need a VAT ID.</span>
    </span>
  </p>
</form>
<script>
  document.querySelectorAll('.tip-target').forEach((target) => {
    const trigger = target.querySelector('[aria-describedby]');
    const tip = target.querySelector('[role="tooltip"]');
    const show = (on) => { tip.hidden = !on; };
    trigger.addEventListener('mouseenter', () => show(true));
    trigger.addEventListener('mouseleave', () => show(false));
    trigger.addEventListener('focus', () => show(true));
    trigger.addEventListener('blur', () => show(false));
    trigger.addEventListener('keydown', (event) => {
      if (event.key === 'Escape') show(false);
    });
  });
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/tooltips-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Hover-only tooltip</title>
<style>
  body { font-family: sans-serif; margin: 40px; }
  .tip-target { position: relative; display: inline-block; }
  [role="tooltip"] {
    position: absolute;
    bottom: 130%;
    inset-inline-start: 0;
    background: #222;
    color: #fff;
    padding: 6px 10px;
    border-radius: 4px;
    font-size: 13px;
    white-space: nowrap;
    display: none;
  }
  .tip-target:hover [role="tooltip"] { display: block; }
</style>
</head>
<body>
<form>
  <label for="vat">VAT ID</label>
  <div class="tip-target">
    <input id="vat" name="vat" title="EU format, e.g. DE123456789.">
    <span role="tooltip" id="vat-tip">EU format, e.g. DE123456789.</span>
  </div>
  <p>
    <span class="tip-target">
      <button type="button" id="help">What is this?</button>
      <span role="tooltip" id="help-tip">Exports above the threshold need a VAT ID.</span>
    </span>
  </p>
</form>
</body>
</html>
```

The baseline reveals the tip on `:hover` alone and duplicates the hint in a `title` attribute: keyboard focus shows nothing, and no `aria-describedby` associates the tip with the control.

## Verification script

Extract to `.tmp/verify_tooltips.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_tooltips.js .tmp/tooltips.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

function tipState(page) {
  return page.evaluate(() => {
    const trigger = document.getElementById('vat');
    const tip = document.getElementById('vat-tip');
    return {
      describedBy: trigger.getAttribute('aria-describedby'),
      tipRole: tip.getAttribute('role'),
      tipVisible: !tip.hidden && getComputedStyle(tip).display !== 'none',
      tipTabbable: tip.hasAttribute('tabindex'),
      activeId: document.activeElement ? document.activeElement.id : '',
    };
  });
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_tooltips.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Focus shows the tip and the association exists
  await page.locator('#vat').focus();
  await page.waitForTimeout(100);
  const focused = await tipState(page);
  expect('trigger references the tip with aria-describedby', focused.describedBy,
    focused.describedBy === 'vat-tip');
  expect('tip has role="tooltip"', focused.tipRole, focused.tipRole === 'tooltip');
  expect('keyboard focus shows the tip', focused.tipVisible, focused.tipVisible === true);

  // Escape dismisses while keeping focus on the trigger
  await page.keyboard.press('Escape');
  await page.waitForTimeout(100);
  const afterEscape = await tipState(page);
  expect('Escape hides the tip', afterEscape.tipVisible, afterEscape.tipVisible === false);
  expect('focus stays on the trigger after Escape', afterEscape.activeId,
    afterEscape.activeId === 'vat');

  // Hover also shows the tip
  await page.locator('#vat').hover();
  await page.waitForTimeout(100);
  const hovered = await tipState(page);
  expect('hover shows the tip', hovered.tipVisible, hovered.tipVisible === true);

  // The tip itself is never a tab stop
  expect('tip is not a tab stop (no tabindex)', focused.tipTabbable, focused.tipTabbable === false);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_tooltips.js .tmp/tooltips-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_tooltips.js .tmp/tooltips.html        # corrected: expect exit 0
```

The baseline must fail the focus-show and association assertions (its tip is hover-only and unreferenced); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

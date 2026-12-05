# Verify toggle switch semantics in a real browser

This reference contains a corrected fixture page, a div-toggle baseline, and a Playwright script that drives a settings switch by click, Space, and label click. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/switch.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Settings switch</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  fieldset { border: 1px solid #ccc; border-radius: 8px; padding: 12px 16px; max-width: 340px; }
  legend { font-weight: bold; padding: 0 6px; }
  label { display: flex; align-items: center; gap: 10px; margin: 10px 0; cursor: pointer; }
  input[type="checkbox"].switch {
    appearance: none;
    width: 44px; height: 24px;
    border-radius: 12px;
    background: #bbb;
    position: relative;
    cursor: pointer;
    transition: background 0.15s;
  }
  input[type="checkbox"].switch::after {
    content: '';
    position: absolute;
    top: 3px; inset-inline-start: 3px;
    width: 18px; height: 18px;
    border-radius: 50%;
    background: #fff;
    transition: transform 0.15s;
  }
  input[type="checkbox"].switch:checked { background: #2c7; }
  input[type="checkbox"].switch:checked::after { transform: translateX(20px); }
  input[type="checkbox"].switch:focus-visible { outline: 2px solid #345; outline-offset: 2px; }
</style>
</head>
<body>
<fieldset>
  <legend>Preferences</legend>
  <label for="notifications">
    <input type="checkbox" role="switch" id="notifications" class="switch">
    Email notifications
  </label>
</fieldset>
<script>
  const notifications = document.getElementById('notifications');
  notifications.setAttribute('aria-checked', String(notifications.checked));
  notifications.addEventListener('change', () => {
    notifications.setAttribute('aria-checked', String(notifications.checked));
  });
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/switch-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Custom div switch</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  fieldset { border: 1px solid #ccc; border-radius: 8px; padding: 12px 16px; max-width: 340px; }
  legend { font-weight: bold; padding: 0 6px; }
  .row { display: flex; align-items: center; gap: 10px; margin: 10px 0; }
  .switch { width: 44px; height: 24px; border-radius: 12px; background: #bbb; position: relative; cursor: pointer; }
  .switch::after { content: ''; position: absolute; top: 3px; left: 3px; width: 18px; height: 18px; border-radius: 50%; background: #fff; transition: transform 0.15s; }
  .switch.on { background: #2c7; }
  .switch.on::after { transform: translateX(20px); }
</style>
</head>
<body>
<fieldset>
  <legend>Preferences</legend>
  <div class="row">
    <span class="switch" id="notifications" tabindex="0"></span>
    <span id="notifications-label">Email notifications</span>
  </div>
</fieldset>
<script>
  document.getElementById('notifications').addEventListener('click', function () {
    this.classList.toggle('on');
  });
</script>
</body>
</html>
```

The baseline is a styled `span` with a click handler: no checkbox semantics, no label association, no Space operation, no `aria-checked`.

## Verification script

Extract to `.tmp/verify_switch.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_switch.js .tmp/switch.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_switch.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  const state = () => page.evaluate(() => {
    const el = document.getElementById('notifications');
    const isInput = el.tagName === 'INPUT';
    return {
      tag: el.tagName,
      role: el.getAttribute('role') || '',
      isInput,
      checked: isInput ? el.checked : null,
      ariaChecked: el.getAttribute('aria-checked'),
      hasLabel: !!document.querySelector('label[for="notifications"]'),
      focusable: isInput || el.hasAttribute('tabindex'),
      outline: getComputedStyle(el).outlineStyle,
    };
  });

  const before = await state();
  expect('switch is a real input element', before.tag, before.tag === 'INPUT');
  expect('it exposes role="switch"', before.role, before.role === 'switch');
  expect('it has an associated <label>', before.hasLabel, before.hasLabel === true);
  expect('initial state is off (unchecked, aria-checked="false")',
    [before.checked, before.ariaChecked], before.checked === false && before.ariaChecked === 'false');

  // Click flips the state
  await page.locator('#notifications').click();
  const afterClick = await state();
  expect('click turns the switch on (checked)', afterClick.checked, afterClick.checked === true);
  expect('click updates aria-checked="true"', afterClick.ariaChecked, afterClick.ariaChecked === 'true');

  // Keyboard: Space on the focused switch flips it back
  await page.locator('#notifications').focus();
  await page.keyboard.press('Space');
  const afterSpace = await state();
  expect('Space on the focused switch toggles it off', afterSpace.checked, afterSpace.checked === false);
  expect('keyboard focus keeps a visible outline (not none)', afterSpace.outline, afterSpace.outline !== 'none');

  // Clicking the visible label flips it (guarded: the baseline has no label element)
  const label = page.locator('label[for="notifications"]');
  if (await label.count() === 0) {
    expect('clicking the label toggles the switch', 'no-label', false);
  } else {
    await label.click();
    const afterLabel = await state();
    expect('clicking the label toggles the switch', afterLabel.checked, afterLabel.checked === true);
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
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_switch.js .tmp/switch-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_switch.js .tmp/switch.html        # corrected: expect exit 0
```

The baseline must fail the input, role, label, and state assertions; the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

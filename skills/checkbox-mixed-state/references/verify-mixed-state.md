# Verify a select-all checkbox's mixed state in a real browser

This reference contains a corrected fixture page, a stateless baseline, and a Playwright script that drives children and the select-all box and measures the three states. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/mixed-state.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Select all with mixed state</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  fieldset { border: 1px solid #ccc; border-radius: 8px; padding: 12px 16px; max-width: 320px; }
  legend { font-weight: bold; padding: 0 6px; }
  label { display: block; margin: 6px 0; }
</style>
</head>
<body>
<fieldset>
  <legend>Export formats</legend>
  <label><input type="checkbox" id="select-all"> Select all</label>
  <hr>
  <label><input type="checkbox" class="child" checked> PDF</label>
  <label><input type="checkbox" class="child"> CSV</label>
  <label><input type="checkbox" class="child"> XML</label>
</fieldset>
<script>
  const selectAll = document.getElementById('select-all');
  const children = Array.from(document.querySelectorAll('.child'));

  function sync() {
    const checked = children.filter((c) => c.checked).length;
    const all = checked === children.length;
    const none = checked === 0;
    selectAll.checked = all;
    selectAll.indeterminate = !none && !all;
    if (selectAll.indeterminate) {
      selectAll.setAttribute('aria-checked', 'mixed');
    } else {
      selectAll.setAttribute('aria-checked', String(all));
    }
  }

  selectAll.addEventListener('change', () => {
    children.forEach((c) => { c.checked = selectAll.checked; });
    sync();
  });
  children.forEach((c) => c.addEventListener('change', sync));
  sync();
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/mixed-state-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Custom select-all without states</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  fieldset { border: 1px solid #ccc; border-radius: 8px; padding: 12px 16px; max-width: 320px; }
  legend { font-weight: bold; padding: 0 6px; }
  label { display: block; margin: 6px 0; }
  #select-all { width: 13px; height: 13px; border: 1px solid #555; display: inline-block; }
  #select-all.all { background: #345; }
</style>
</head>
<body>
<fieldset>
  <legend>Export formats</legend>
  <div><span id="select-all" tabindex="0"></span> Select all</div>
  <hr>
  <label><input type="checkbox" class="child" checked> PDF</label>
  <label><input type="checkbox" class="child"> CSV</label>
  <label><input type="checkbox" class="child"> XML</label>
</fieldset>
<script>
  const selectAll = document.getElementById('select-all');
  const children = Array.from(document.querySelectorAll('.child'));
  selectAll.addEventListener('click', () => {
    const anyChecked = children.some((c) => c.checked);
    children.forEach((c) => { c.checked = !anyChecked; });
    selectAll.classList.toggle('all', !anyChecked);
  });
</script>
</body>
</html>
```

The baseline is a styled `span` with a click handler: no checkbox semantics, no mixed state, no `aria-checked`, and Space does nothing.

## Verification script

Extract to `.tmp/verify_mixed_state.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_mixed_state.js .tmp/mixed-state.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

function stateOf(page) {
  return page.evaluate(() => {
    const box = document.getElementById('select-all');
    const children = Array.from(document.querySelectorAll('.child'));
    return {
      tag: box.tagName,
      type: box.getAttribute('type') || '',
      role: box.getAttribute('role') || '',
      checked: box.checked === undefined ? null : box.checked,
      indeterminate: box.indeterminate === undefined ? null : box.indeterminate,
      ariaChecked: box.getAttribute('aria-checked'),
      childrenChecked: children.filter((c) => c.checked).length,
    };
  });
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_mixed_state.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Initial: PDF pre-checked -> mixed
  const initial = await stateOf(page);
  expect('select-all is a real input[type=checkbox]', [initial.tag, initial.type],
    initial.tag === 'INPUT' && initial.type === 'checkbox');
  expect('one of three children checked shows mixed state',
    [initial.indeterminate, initial.ariaChecked, initial.childrenChecked],
    initial.indeterminate === true && initial.ariaChecked === 'mixed' && initial.childrenChecked === 1);

  // Check another child with the keyboard -> all checked
  await page.locator('.child:not(:checked)').first().check();
  const second = await page.evaluate(async () => {
    const boxes = Array.from(document.querySelectorAll('.child:not(:checked)'));
    return boxes.length;
  });
  const afterSecond = await stateOf(page);
  expect(`checking a second child drives toward checked (children checked: ${afterSecond.childrenChecked})`,
    afterSecond.childrenChecked, afterSecond.childrenChecked === 2 && afterSecond.indeterminate === true);

  await page.locator('.child:not(:checked)').first().check();
  const all = await stateOf(page);
  expect('all children checked shows checked (not indeterminate)',
    [all.checked, all.indeterminate, all.ariaChecked],
    all.checked === true && all.indeterminate === false && all.ariaChecked === 'true');

  // Space on the focused select-all box unchecks all children
  await page.locator('#select-all').focus();
  await page.keyboard.press('Space');
  const afterSpace = await stateOf(page);
  expect('Space on select-all unchecks all children',
    [afterSpace.checked, afterSpace.childrenChecked],
    afterSpace.checked === false && afterSpace.childrenChecked === 0);

  // Space again checks all children
  await page.keyboard.press('Space');
  const afterSpace2 = await stateOf(page);
  expect('Space again re-checks all children',
    [afterSpace2.checked, afterSpace2.childrenChecked],
    afterSpace2.checked === true && afterSpace2.childrenChecked === 3);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_mixed_state.js .tmp/mixed-state-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_mixed_state.js .tmp/mixed-state.html         # corrected: expect exit 0
```

The baseline must fail the semantics and state assertions (its `span` exposes no checkbox semantics and no mixed state); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

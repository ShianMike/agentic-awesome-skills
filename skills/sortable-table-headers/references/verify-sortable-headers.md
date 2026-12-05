# Verify sortable table headers in a real browser

This reference contains a corrected fixture page, a th-click baseline, and a Playwright script that sorts by mouse and keyboard and measures order and `aria-sort`. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/sortable-table.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Sortable table</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  table { border-collapse: collapse; }
  th, td { border: 1px solid #ccc; padding: 8px 14px; text-align: left; }
  th button { font: inherit; border: 0; background: none; padding: 0; cursor: pointer; }
</style>
</head>
<body>
<table id="board">
  <thead>
    <tr>
      <th id="name-head" scope="col"><button type="button" id="sort-name">Name</button></th>
      <th id="score-head" scope="col"><button type="button" id="sort-score">Score <span id="score-arrow"></span></button></th>
    </tr>
  </thead>
  <tbody id="rows">
    <tr><td>Ada</td><td data-score="42">42</td></tr>
    <tr><td>Ken</td><td data-score="17">17</td></tr>
    <tr><td>Mei</td><td data-score="91">91</td></tr>
  </tbody>
</table>
<script>
  const tbody = document.getElementById('rows');
  const scoreHead = document.getElementById('score-head');
  const arrow = document.getElementById('score-arrow');
  let direction = null;

  function sortByScore(dir) {
    const rows = Array.from(tbody.querySelectorAll('tr'));
    rows.sort((a, b) =>
      dir === 'ascending'
        ? Number(a.querySelector('[data-score]').dataset.score) - Number(b.querySelector('[data-score]').dataset.score)
        : Number(b.querySelector('[data-score]').dataset.score) - Number(a.querySelector('[data-score]').dataset.score));
    rows.forEach((row) => tbody.appendChild(row));
  }

  document.getElementById('sort-score').addEventListener('click', () => {
    direction = direction === 'ascending' ? 'descending' : 'ascending';
    sortByScore(direction);
    scoreHead.setAttribute('aria-sort', direction);
    arrow.textContent = direction === 'ascending' ? '\u2191' : '\u2193';
  });
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/sortable-table-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>th-click sorting</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  table { border-collapse: collapse; }
  th, td { border: 1px solid #ccc; padding: 8px 14px; text-align: left; }
  th#score-head { cursor: pointer; }
</style>
</head>
<body>
<table id="board">
  <thead>
    <tr>
      <th id="name-head" scope="col">Name</th>
      <th id="score-head" scope="col">Score</th>
    </tr>
  </thead>
  <tbody id="rows">
    <tr><td>Ada</td><td data-score="42">42</td></tr>
    <tr><td>Ken</td><td data-score="17">17</td></tr>
    <tr><td>Mei</td><td data-score="91">91</td></tr>
  </tbody>
</table>
<script>
  document.getElementById('score-head').addEventListener('click', () => {
    const tbody = document.getElementById('rows');
    const rows = Array.from(tbody.querySelectorAll('tr'));
    rows.sort((a, b) => Number(b.querySelector('[data-score]').dataset.score) - Number(a.querySelector('[data-score]').dataset.score));
    rows.forEach((row) => tbody.appendChild(row));
  });
</script>
</body>
</html>
```

The baseline puts the handler on the `th` with no button, no `aria-sort`, and no indicator: keyboard users cannot sort and assistive tech cannot hear the order.

## Verification script

Extract to `.tmp/verify_sortable.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_sortable.js .tmp/sortable-table.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_sortable.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  const firstRowName = () => page.evaluate(() => document.querySelector('#rows tr td').textContent);
  const ariaSort = () => page.evaluate(() => document.getElementById('score-head').getAttribute('aria-sort'));
  const hasButton = () => page.evaluate(() => document.getElementById('score-head').querySelector('button') !== null);

  expect('header contains a real button', await hasButton(), (await hasButton()) === true);

  // Click once: ascending
  await page.locator('#sort-score, #score-head').first().click();
  await page.waitForTimeout(100);
  expect('first click sorts ascending (Ken, 17)', await firstRowName(), (await firstRowName()) === 'Ken');
  expect('active header exposes aria-sort="ascending"', await ariaSort(), (await ariaSort()) === 'ascending');

  // Click again: descending
  await page.locator('#sort-score, #score-head').first().click();
  await page.waitForTimeout(100);
  expect('second click sorts descending (Mei, 91)', await firstRowName(), (await firstRowName()) === 'Mei');
  expect('active header exposes aria-sort="descending"', await ariaSort(), (await ariaSort()) === 'descending');

  // Keyboard: Enter on the focused button sorts
  const button = page.locator('#sort-score');
  if (await button.count()) {
    await button.focus();
    await page.keyboard.press('Enter');
    await page.waitForTimeout(100);
    expect('Enter on the focused header button sorts (Ken ascending)',
      await firstRowName(), (await firstRowName()) === 'Ken');
    expect('aria-sort tracks the keyboard sort', await ariaSort(), (await ariaSort()) === 'ascending');
  } else {
    expect('Enter on the focused header button sorts', 'no-button', false);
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
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_sortable.js .tmp/sortable-table-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_sortable.js .tmp/sortable-table.html         # corrected: expect exit 0
```

The baseline must fail the button, aria-sort, and keyboard assertions; the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

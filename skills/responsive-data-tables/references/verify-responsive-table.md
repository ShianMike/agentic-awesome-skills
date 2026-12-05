# Verify a responsive data table at mobile and desktop widths

This reference contains a corrected fixture page, a naive wide-table baseline, and a Playwright script that measures the table at 375px and 1280px. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/responsive-table.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Responsive data table</title>
<style>
  body { font-family: sans-serif; margin: 16px; }
  h1 { font-size: 18px; }
  table { border-collapse: collapse; width: 100%; }
  th, td { border: 1px solid #ccc; padding: 8px; text-align: left; }
  th { background: #f0f0f0; }
  @media (max-width: 719px) {
    table, thead, tbody, tr, td { display: block; }
    thead { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
    table { border: none; }
    tr { border: 1px solid #ccc; border-radius: 8px; margin-bottom: 12px; padding: 8px; }
    td { border: none; border-top: 1px solid #eee; display: flex; justify-content: space-between; gap: 12px; padding: 8px 4px; }
    td:first-child { border-top: none; }
    td::before { content: attr(data-label); font-weight: bold; }
  }
</style>
</head>
<body>
<h1>Team roster</h1>
<table id="roster">
  <thead>
    <tr><th scope="col">Name</th><th scope="col">Role</th><th scope="col">Region</th><th scope="col">Status</th></tr>
  </thead>
  <tbody>
    <tr>
      <td data-label="Name">Ada Marlowe</td>
      <td data-label="Role">Product engineer</td>
      <td data-label="Region">EMEA</td>
      <td data-label="Status">Active</td>
    </tr>
    <tr>
      <td data-label="Name">Ken Osei</td>
      <td data-label="Role">Support lead</td>
      <td data-label="Region">AMER</td>
      <td data-label="Status">On leave</td>
    </tr>
    <tr>
      <td data-label="Name">Mei Tanaka</td>
      <td data-label="Role">Designer</td>
      <td data-label="Region">APAC</td>
      <td data-label="Status">Active</td>
    </tr>
  </tbody>
</table>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/responsive-table-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Wide table</title>
<style>
  body { font-family: sans-serif; margin: 16px; }
  h1 { font-size: 18px; }
  table { border-collapse: collapse; min-width: 640px; width: 100%; }
  th, td { border: 1px solid #ccc; padding: 8px; text-align: left; white-space: nowrap; }
  th { background: #f0f0f0; }
</style>
</head>
<body>
<h1>Team roster</h1>
<table id="roster">
  <thead>
    <tr><th scope="col">Name</th><th scope="col">Role</th><th scope="col">Region</th><th scope="col">Status</th></tr>
  </thead>
  <tbody>
    <tr>
      <td data-label="Name">Ada Marlowe</td>
      <td data-label="Role">Product engineer</td>
      <td data-label="Region">EMEA</td>
      <td data-label="Status">Active</td>
    </tr>
    <tr>
      <td data-label="Name">Ken Osei</td>
      <td data-label="Role">Support lead</td>
      <td data-label="Region">AMER</td>
      <td data-label="Status">On leave</td>
    </tr>
    <tr>
      <td data-label="Name">Mei Tanaka</td>
      <td data-label="Role">Designer</td>
      <td data-label="Region">APAC</td>
      <td data-label="Status">Active</td>
    </tr>
  </tbody>
</table>
</body>
</html>
```

The naive version keeps a 640px minimum width on every viewport: on a 375px phone the page itself scrolls sideways and no cell carries a visible label.

## Verification script

Extract to `.tmp/verify_table.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_table.js .tmp/responsive-table.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_table.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Mobile: no horizontal overflow, per-cell labels, stacked rows
  await page.setViewportSize({ width: 375, height: 800 });
  const mobile = await page.evaluate(() => ({
    scrollWidth: document.documentElement.scrollWidth,
    innerWidth: window.innerWidth,
    tableDisplay: getComputedStyle(document.getElementById('roster')).display,
    theadInDom: document.querySelector('thead') !== null,
    theadClipped: getComputedStyle(document.querySelector('thead')).position === 'absolute',
  }));
  expect('375px: no horizontal overflow on the page', [mobile.scrollWidth, mobile.innerWidth],
    mobile.scrollWidth <= mobile.innerWidth + 1);
  expect('375px: table is restacked (display: block)', mobile.tableDisplay, mobile.tableDisplay === 'block');
  expect('375px: thead stays in the DOM but out of the visual flow',
    [mobile.theadInDom, mobile.theadClipped], mobile.theadInDom === true && mobile.theadClipped === true);

  const labels = await page.evaluate(() =>
    Array.from(document.querySelectorAll('#roster tbody tr:first-child td')).map((td) => ({
      label: getComputedStyle(td, '::before').content,
      text: td.textContent.trim(),
    })));
  expect('375px: every first-row cell shows its data-label', labels,
    labels.length === 4 && labels.every((c) => c.label === '"Name"' || c.label === '"Role"' ||
      c.label === '"Region"' || c.label === '"Status"') &&
      labels[0].label === '"Name"' && labels[1].label === '"Role"' &&
      labels[2].label === '"Region"' && labels[3].label === '"Status"');

  const rows = await page.evaluate(() => {
    const rects = Array.from(document.querySelectorAll('#roster tbody tr')).map((tr) => tr.getBoundingClientRect());
    const viewport = window.innerWidth;
    return { rects, viewport,
      stacked: rects.every((r, i) => i === 0 || rects[i - 1].bottom <= r.top + 1),
      inside: rects.every((r) => r.right <= viewport + 1) };
  });
  expect('375px: rows stack vertically', rows.stacked, rows.stacked === true);
  expect('375px: every row fits inside the viewport', rows.inside, rows.inside === true);

  // Desktop: real table, aligned columns, no leaked labels
  await page.setViewportSize({ width: 1280, height: 800 });
  const desktop = await page.evaluate(() => {
    const table = document.getElementById('roster');
    const headers = Array.from(table.querySelectorAll('thead th')).map((th) => th.getBoundingClientRect().x);
    const firstRow = Array.from(table.querySelectorAll('tbody tr:first-child td')).map((td) => td.getBoundingClientRect().x);
    const aligned = headers.length === firstRow.length && headers.every((x, i) => Math.abs(x - firstRow[i]) < 1);
    return {
      display: getComputedStyle(table).display,
      aligned,
      leakedLabel: getComputedStyle(table.querySelector('tbody td'), '::before').content,
      headerVisible: table.querySelector('thead th').getBoundingClientRect().height > 0,
    };
  });
  expect('1280px: table renders as a table', desktop.display, desktop.display === 'table');
  expect('1280px: header cells align with data columns', desktop.aligned, desktop.aligned === true);
  expect('1280px: header row is visible', desktop.headerVisible, desktop.headerVisible === true);
  expect('1280px: no mobile ::before label leaks', desktop.leakedLabel, desktop.leakedLabel === 'none');

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_table.js .tmp/responsive-table-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_table.js .tmp/responsive-table.html          # corrected: expect exit 0
```

The baseline must fail at least the overflow, stacking, and label assertions; the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

# Verify sticky table headers in a real browser

This reference contains a corrected fixture page, a plain baseline, and a Playwright script that scrolls a long table and measures header stickiness. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/sticky-table.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Sticky table header</title>
<style>
  body { font-family: sans-serif; margin: 0; }
  h1 { font-size: 18px; margin: 12px 16px; }
  table { border-collapse: separate; border-spacing: 0; width: 100%; }
  th, td { padding: 10px 16px; text-align: left; }
  thead th {
    position: sticky;
    top: 0;
    background: #f5f5f5;
    box-shadow: inset 0 -1px 0 #bbb;
    z-index: 1;
  }
  tbody tr:nth-child(even) { background: #fafafa; }
  tbody td { border-bottom: 1px solid #eee; }
</style>
</head>
<body>
<h1>Invoices</h1>
<table id="invoice-table">
  <thead>
    <tr><th scope="col">Invoice</th><th scope="col">Customer</th><th scope="col">Amount</th><th scope="col">Status</th></tr>
  </thead>
  <tbody id="rows"></tbody>
</table>
<script>
  const tbody = document.getElementById('rows');
  for (let i = 1; i <= 60; i += 1) {
    const tr = document.createElement('tr');
    tr.innerHTML = `<td>INV-${String(i).padStart(3, '0')}</td><td>Customer ${i}</td><td>$${(i * 37).toFixed(2)}</td><td>${i % 3 === 0 ? 'Paid' : 'Open'}</td>`;
    tbody.appendChild(tr);
  }
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/sticky-table-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Plain table header</title>
<style>
  body { font-family: sans-serif; margin: 0; }
  h1 { font-size: 18px; margin: 12px 16px; }
  table { border-collapse: collapse; width: 100%; }
  th, td { padding: 10px 16px; text-align: left; border-bottom: 1px solid #ddd; }
  thead th { background: #f5f5f5; border-bottom: 2px solid #bbb; }
</style>
</head>
<body>
<h1>Invoices</h1>
<table id="invoice-table">
  <thead>
    <tr><th scope="col">Invoice</th><th scope="col">Customer</th><th scope="col">Amount</th><th scope="col">Status</th></tr>
  </thead>
  <tbody id="rows"></tbody>
</table>
<script>
  const tbody = document.getElementById('rows');
  for (let i = 1; i <= 60; i += 1) {
    const tr = document.createElement('tr');
    tr.innerHTML = `<td>INV-${String(i).padStart(3, '0')}</td><td>Customer ${i}</td><td>$${(i * 37).toFixed(2)}</td><td>${i % 3 === 0 ? 'Paid' : 'Open'}</td>`;
    tbody.appendChild(tr);
  }
</script>
</body>
</html>
```

The baseline is a normal table: scrolling moves the header away with everything else.

## Verification script

Extract to `.tmp/verify_sticky_headers.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_sticky_headers.js .tmp/sticky-table.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function headerState(page) {
  return page.evaluate(() => {
    const ths = Array.from(document.querySelectorAll('thead th'));
    const firstRow = Array.from(document.querySelectorAll('tbody tr:first-child td'));
    return {
      headerTop: ths.length ? ths[0].getBoundingClientRect().top : null,
      headerPosition: ths.length ? getComputedStyle(ths[0]).position : '',
      separator: ths.length ? getComputedStyle(ths[0]).boxShadow : 'none',
      headerXs: ths.map((th) => th.getBoundingClientRect().x),
      dataXs: firstRow.map((td) => td.getBoundingClientRect().x),
      firstRowTop: firstRow.length ? firstRow[0].getBoundingClientRect().top : null,
      scrolledPastHeader: firstRow.length ? firstRow[0].getBoundingClientRect().top < 0 : false,
    };
  });
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_sticky_headers.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage({ viewport: { width: 900, height: 500 } });
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  await page.evaluate(() => window.scrollTo(0, 1500));
  await page.waitForTimeout(150);

  const state = await headerState(page);
  expect('header uses position: sticky', state.headerPosition, state.headerPosition === 'sticky');
  expect('after scrolling 1500px the header stays pinned at the viewport top',
    [Math.round(state.headerTop), state.scrolledPastHeader],
    state.headerTop !== null && Math.abs(state.headerTop) < 1 && state.scrolledPastHeader === true);
  expect('the separator is still painted (box-shadow, not a lost border)',
    state.separator, state.separator !== 'none' && state.separator.length > 0);
  const aligned = state.headerXs.length === state.dataXs.length &&
    state.headerXs.every((x, i) => Math.abs(x - state.dataXs[i]) < 1);
  expect('header cells stay aligned with the data columns after scrolling', aligned, aligned);

  const overflow = await page.evaluate(() => document.documentElement.scrollWidth > window.innerWidth + 1);
  expect('no horizontal overflow introduced', overflow, overflow === false);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_sticky_headers.js .tmp/sticky-table-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_sticky_headers.js .tmp/sticky-table.html        # corrected: expect exit 0
```

The baseline must fail the pinning assertions (its header scrolls away and its position is `table-header`-related static, not `sticky`); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

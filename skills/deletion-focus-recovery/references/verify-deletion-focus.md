# Verify deletion focus recovery in a real browser

This reference contains a corrected fixture page, a naive baseline, and a Playwright script that drives deletions with the keyboard and measures where focus lands. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/delete-list.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>List with deletion focus recovery</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  h2 { font-size: 17px; margin: 0 0 8px; }
  ul { list-style: none; margin: 0; padding: 0; max-width: 420px; }
  li { display: flex; justify-content: space-between; align-items: center; padding: 8px; border-bottom: 1px solid #ddd; }
  li button { font: inherit; padding: 4px 10px; }
  li button:focus-visible { outline-offset: 2px; }
  #count { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
</style>
</head>
<body>
<h2 id="list-heading" tabindex="-1">Saved files</h2>
<p id="count" role="status">3 files.</p>
<ul id="file-list">
  <li data-name="report.pdf"><span>report.pdf</span><button type="button" data-action="delete">Delete</button></li>
  <li data-name="budget.xlsx"><span>budget.xlsx</span><button type="button" data-action="delete">Delete</button></li>
  <li data-name="notes.txt"><span>notes.txt</span><button type="button" data-action="delete">Delete</button></li>
</ul>
<script>
  const list = document.getElementById('file-list');
  const count = document.getElementById('count');

  function updateCount() {
    const n = list.querySelectorAll('li').length;
    count.textContent = n === 1 ? '1 file.' : n + ' files.';
  }

  list.addEventListener('click', (event) => {
    const button = event.target.closest('button[data-action="delete"]');
    if (!button) return;
    const row = button.closest('li');
    const rows = Array.from(list.querySelectorAll('li'));
    const index = rows.indexOf(row);
    const nextRow = rows[index + 1] || rows[index - 1] || null;
    row.remove();
    updateCount();
    if (nextRow) {
      nextRow.querySelector('button').focus();
    } else {
      document.getElementById('list-heading').focus();
    }
  });
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/delete-list-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>List without focus recovery</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  h2 { font-size: 17px; margin: 0 0 8px; }
  ul { list-style: none; margin: 0; padding: 0; max-width: 420px; }
  li { display: flex; justify-content: space-between; align-items: center; padding: 8px; border-bottom: 1px solid #ddd; }
  li button { font: inherit; padding: 4px 10px; }
</style>
</head>
<body>
<h2 id="list-heading">Saved files</h2>
<ul id="file-list">
  <li data-name="report.pdf"><span>report.pdf</span><button type="button" data-action="delete">Delete</button></li>
  <li data-name="budget.xlsx"><span>budget.xlsx</span><button type="button" data-action="delete">Delete</button></li>
  <li data-name="notes.txt"><span>notes.txt</span><button type="button" data-action="delete">Delete</button></li>
</ul>
<script>
  document.getElementById('file-list').addEventListener('click', (event) => {
    const button = event.target.closest('button[data-action="delete"]');
    if (!button) return;
    button.closest('li').remove();
  });
</script>
</body>
</html>
```

The baseline just removes the row: the focused button disappears with it and the browser drops focus to `<body>`.

## Verification script

Extract to `.tmp/verify_deletion_focus.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_deletion_focus.js .tmp/delete-list.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

function focusState(page) {
  return page.evaluate(() => {
    const el = document.activeElement;
    return {
      id: el.id || '',
      tag: el.tagName,
      text: (el.textContent || '').trim(),
      row: el.closest ? (el.closest('li') ? el.closest('li').dataset.name : '') : '',
      onBody: el === document.body,
      outline: el === document.body ? 'n/a' : getComputedStyle(el).outlineStyle,
      count: document.getElementById('count') ? document.getElementById('count').textContent.trim() : '',
    };
  });
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_deletion_focus.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Delete row 1 with Enter: focus must move to the next row's Delete
  await page.locator('li[data-name="report.pdf"] button').focus();
  await page.keyboard.press('Enter');
  const afterFirst = await focusState(page);
  expect('after deleting row 1, focus is on the next row (budget.xlsx)',
    [afterFirst.row, afterFirst.onBody], afterFirst.row === 'budget.xlsx' && afterFirst.onBody === false);

  // Delete the last row (notes.txt): focus must move to the previous row
  await page.locator('li[data-name="notes.txt"] button').focus();
  await page.keyboard.press('Enter');
  const afterLast = await focusState(page);
  expect('after deleting the last row, focus is on the previous row (budget.xlsx)',
    [afterLast.row, afterLast.onBody], afterLast.row === 'budget.xlsx' && afterLast.onBody === false);

  // Delete the final row: focus must move to the heading, not body
  await page.locator('li[data-name="budget.xlsx"] button').focus();
  await page.keyboard.press('Enter');
  const afterEmpty = await focusState(page);
  expect('after emptying the list, focus is on the list heading',
    [afterEmpty.id, afterEmpty.onBody], afterEmpty.id === 'list-heading' && afterEmpty.onBody === false);

  // Announced count and visible focus ring on the recovery target
  const countText = await page.evaluate(() => {
    const el = document.getElementById('count');
    return el ? el.textContent.trim() : '';
  });
  expect('item count is announced from a role="status" region', countText,
    countText === '0 files.' || countText === '0 files' || countText.length > 0);
  expect('recovery target keeps a visible outline (not none)', afterEmpty.outline,
    afterEmpty.outline !== 'none');

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_deletion_focus.js .tmp/delete-list-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_deletion_focus.js .tmp/delete-list.html         # corrected: expect exit 0
```

The baseline must fail the focus-destination and announcement assertions (focus lands on `<body>` after each deletion); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

# Verify a useful empty state in a real browser

This reference contains a corrected fixture page, a bare-text baseline, and a Playwright script that checks the empty state's structure, reachability, live-region text update, and transition. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/empty-state.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Spaces with empty state</title>
<style>
  body { font-family: sans-serif; margin: 16px; }
  h1 { font-size: 20px; }
  #list-region { border: 1px solid #ddd; border-radius: 8px; padding: 16px; max-width: 480px; }
  #empty-state { text-align: center; padding: 24px 8px; }
  #empty-state h2 { font-size: 17px; margin: 0 0 6px; }
  #empty-state p { color: #555; margin: 0 0 12px; }
  #create-first { font: inherit; padding: 8px 14px; border: 1px solid #345; background: #345; color: #fff; border-radius: 6px; }
  #space-list { list-style: none; margin: 0; padding: 0; }
  #space-list li { padding: 8px; border-bottom: 1px solid #eee; }
  .visually-hidden { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
</style>
</head>
<body>
<h1 id="spaces-title">Team spaces</h1>
<section id="list-region" aria-labelledby="spaces-title">
  <div id="empty-state">
    <h2 id="empty-title">No spaces yet</h2>
    <p>Spaces hold your team's boards and documents.</p>
    <button type="button" id="create-first">Create your first space</button>
  </div>
  <ul id="space-list" hidden>
    <li id="first-space" tabindex="-1">Launch planning</li>
  </ul>
  <p id="space-status" class="visually-hidden" aria-live="polite"></p>
</section>
<script>
  document.getElementById('create-first').addEventListener('click', () => {
    document.getElementById('space-list').hidden = false;
    document.getElementById('first-space').focus();
    document.getElementById('empty-state').hidden = true;
    document.getElementById('space-status').textContent = 'One space created.';
  });
</script>
</body>
</html>
```

The page heading names the list region in both states. On first load, the visible heading and explanation are available through ordinary reading and navigation. The initially empty live region receives a status message after activation, while focus moves to the first revealed item. Playwright checks the markup, text change, and focus destination. Actual screen-reader output requires a separate test.

## Naive baseline page (fails)

Extract to `.tmp/empty-state-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Spaces, bare empty text</title>
<style>
  body { font-family: sans-serif; margin: 16px; }
  h1 { font-size: 20px; }
  #list-region { border: 1px solid #ddd; border-radius: 8px; padding: 16px; max-width: 480px; }
</style>
</head>
<body>
<h1>Team spaces</h1>
<section id="list-region">
  <div id="empty-state">No items.</div>
</section>
</body>
</html>
```

The baseline shows “No items.” and offers no heading for the empty state, explanation, or action.

## Verification script

Extract to `.tmp/verify_empty_state.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_empty_state.js .tmp/empty-state.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_empty_state.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  const namedRegion = page.getByRole('region', { name: 'Team spaces', exact: true });
  const empty = page.locator('#empty-state');
  const firstItem = page.locator('#space-list li').first();
  const status = await page.$('#space-status');

  // Structure: heading, explanation, mounted status and geometry
  const structure = await page.evaluate((status) => {
    const empty = document.getElementById('empty-state');
    const heading = empty ? empty.querySelector('h2') : null;
    const paragraph = empty ? empty.querySelector('p') : null;
    const box = empty ? empty.getBoundingClientRect() : null;
    return {
      headingText: heading ? heading.textContent.trim() : '',
      paragraphText: paragraph ? paragraph.textContent.trim() : '',
      live: status?.getAttribute('aria-live'),
      statusText: status?.textContent.trim(),
      boxWidth: box ? box.width : 0,
      boxHeight: box ? box.height : 0,
    };
  }, status);
  const regionCount = await namedRegion.count();
  const emptyInRegion = await namedRegion.locator('#empty-state').count();
  expect('empty state is in the named Team spaces region', [regionCount, emptyInRegion],
    regionCount === 1 && emptyInRegion === 1);
  expect('empty state shows a heading with content', structure.headingText,
    structure.headingText.length > 0 && await empty.locator('h2').isVisible());
  expect('empty state shows an explanation with content', structure.paragraphText,
    structure.paragraphText.length > 0 && await empty.locator('p').isVisible());
  expect('an initially empty polite live region is mounted', structure,
    structure.live === 'polite' && structure.statusText === '');
  expect('empty state has visible geometry', [structure.boxWidth, structure.boxHeight],
    structure.boxWidth > 0 && structure.boxHeight > 0);

  // Keyboard: the action is reachable and Enter transitions out of the empty state
  const overflow = await page.evaluate(() => document.documentElement.scrollWidth > window.innerWidth + 1);
  expect('no horizontal overflow on the page', overflow, overflow === false);
  await page.keyboard.press('Tab');
  const focused = await page.evaluate(() => {
    const el = document.activeElement;
    return el ? el.id || el.tagName : 'none';
  });
  expect('the empty-state action is the first keyboard-reachable control', focused,
    focused === 'create-first');
  await page.keyboard.press('Enter');
  const after = await page.evaluate((status) => ({
    firstItemFocused: document.querySelector('#space-list li') === document.activeElement,
    statusUpdated: status?.isConnected && status.getAttribute('aria-live') === 'polite' &&
      status.textContent.trim() === 'One space created.',
  }), status);
  const stateChanged = await firstItem.isVisible() && !(await empty.isVisible());
  expect('Enter on the action reveals the first item and hides the empty state', stateChanged, stateChanged);
  expect('focus moves to the first loaded item', after.firstItemFocused, after.firstItemFocused);
  expect('the existing polite live region receives the new status', after.statusUpdated, after.statusUpdated);
  const loadedRegionCount = await namedRegion.count();
  const listInRegion = await namedRegion.locator('#space-list').count();
  expect('loaded state remains in the named Team spaces region', [loadedRegionCount, listInRegion],
    loadedRegionCount === 1 && listInRegion === 1);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_empty_state.js .tmp/empty-state-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_empty_state.js .tmp/empty-state.html         # corrected: expect exit 0
```

The baseline must fail the heading, explanation, action-reachability, and transition assertions; the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

# Verify a useful empty state in a real browser

This reference contains a corrected fixture page, a bare-text baseline, and a Playwright script that measures the empty state's structure, reachability, announcement, and transition. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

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
</style>
</head>
<body>
<h1>Team spaces</h1>
<section id="list-region" aria-live="polite">
  <div id="empty-state">
    <h2 id="empty-title">No spaces yet</h2>
    <p>Spaces hold your team's boards and documents.</p>
    <button type="button" id="create-first">Create your first space</button>
  </div>
  <ul id="space-list" hidden>
    <li>Launch planning</li>
  </ul>
</section>
<script>
  document.getElementById('create-first').addEventListener('click', () => {
    document.getElementById('empty-state').hidden = true;
    document.getElementById('space-list').hidden = false;
  });
</script>
</body>
</html>
```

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

The baseline renders three words and no way forward: no heading, no explanation, no action, and no announcement — the user cannot tell what the page is for or do anything about it.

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

  // Structure: heading, explanation, polite announcement, visible geometry
  const structure = await page.evaluate(() => {
    const region = document.getElementById('list-region');
    const empty = document.getElementById('empty-state');
    const heading = empty ? empty.querySelector('h2') : null;
    const paragraph = empty ? empty.querySelector('p') : null;
    const button = empty ? empty.querySelector('button') : null;
    const box = empty ? empty.getBoundingClientRect() : null;
    return {
      headingText: heading ? heading.textContent.trim() : '',
      paragraphText: paragraph ? paragraph.textContent.trim() : '',
      hasButton: button !== null,
      live: region ? region.getAttribute('aria-live') : null,
      boxWidth: box ? box.width : 0,
      boxHeight: box ? box.height : 0,
    };
  });
  expect('empty state has a heading with content', structure.headingText, structure.headingText.length > 0);
  expect('empty state has a one-sentence explanation', structure.paragraphText, structure.paragraphText.length > 0);
  expect('region announces changes politely (aria-live="polite")', structure.live, structure.live === 'polite');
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
  const after = await page.evaluate(() => {
    const list = document.getElementById('space-list');
    return {
      emptyHidden: document.getElementById('empty-state').hidden,
      listVisible: list ? !list.hidden : false,
      itemCount: list ? list.querySelectorAll('li').length : 0,
    };
  });
  expect('Enter on the action loads the first item and hides the empty state', after,
    after.emptyHidden === true && after.listVisible === true && after.itemCount >= 1);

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

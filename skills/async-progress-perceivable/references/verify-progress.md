# Verify perceivable async progress in a real browser

This reference contains a corrected fixture page, a spinner baseline, and a Playwright script that drives a simulated batch import and measures the progress semantics. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/progress.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Import progress</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  progress { width: 240px; height: 14px; }
  #progress-text { margin-left: 10px; }
  #status { margin-top: 8px; }
</style>
</head>
<body>
<main>
  <p>
    <progress id="bar" max="12" value="0" aria-label="Import progress"></progress>
    <span id="progress-text">0%</span>
  </p>
  <p id="status" role="status"></p>
  <button type="button" id="start">Start import</button>
</main>
<script>
  const bar = document.getElementById('bar');
  const text = document.getElementById('progress-text');
  const status = document.getElementById('status');
  const button = document.getElementById('start');

  button.addEventListener('click', () => {
    button.disabled = true;
    bar.value = 0;
    status.textContent = 'Importing 12 records…';
    let done = 0;
    const tick = setInterval(() => {
      done += 1;
      bar.value = done;
      text.textContent = Math.round((done / 12) * 100) + '%';
      if (done === 12) {
        clearInterval(tick);
        status.textContent = 'Import complete: 12 records.';
        button.disabled = false;
      }
    }, 120);
  });
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/progress-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Spinner import</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  .spinner { display: inline-block; width: 18px; height: 18px; border: 3px solid #ccc; border-top-color: #345; border-radius: 50%; animation: spin 0.9s linear infinite; }
  @keyframes spin { to { transform: rotate(360deg); } }
</style>
</head>
<body>
<main>
  <p><span class="spinner" id="spinner" hidden></span> <span id="progress-text"></span></p>
  <button type="button" id="start">Start import</button>
</main>
<script>
  document.getElementById('start').addEventListener('click', () => {
    const spinner = document.getElementById('spinner');
    spinner.hidden = false;
    setTimeout(() => { spinner.hidden = true; }, 1600);
  });
</script>
</body>
</html>
```

The baseline spins: no role, no value, no announcements — users cannot distinguish "working" from "stuck".

## Verification script

Extract to `.tmp/verify_progress.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_progress.js .tmp/progress.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_progress.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  await page.click('#start');
  await page.waitForTimeout(600);

  const midRun = await page.evaluate(() => {
    const bar = document.getElementById('bar');
    const role = bar ? bar.getAttribute('role') || 'progressbar-native' : null;
    const ariaRole = bar ? bar.getAttribute('role') : null;
    return {
      hasProgressElement: bar !== null,
      nativeRole: role,
      ariaRole: ariaRole,
      valueNow: bar ? bar.value : null,
      valueMax: bar ? bar.max : null,
      text: document.getElementById('progress-text').textContent.trim(),
      status: (document.getElementById('status') || {}).textContent || undefined,
      statusRole: document.getElementById('status') ? document.getElementById('status').getAttribute('role') : null,
    };
  });

  expect('progress element exists', midRun.hasProgressElement, midRun.hasProgressElement === true);
  expect('it is a <progress> element (role progressbar semantics)',
    [midRun.nativeRole, typeof midRun.valueNow], typeof midRun.valueNow === 'number');
  expect('value advanced mid-run (0 < value < max)', [midRun.valueNow, midRun.valueMax],
    midRun.valueNow > 0 && midRun.valueNow < 12);
  expect('visible percentage text tracks the value', midRun.text, /%$/.test(midRun.text) && midRun.text !== '0%');
  expect('start is announced from a polite status region',
    [midRun.status, midRun.statusRole], typeof midRun.status === 'string' && midRun.status.length > 0 && midRun.statusRole === 'status');

  await page.waitForTimeout(1400);
  const done = await page.evaluate(() => {
    const bar = document.getElementById('bar');
    const status = document.getElementById('status');
    return {
      valueNow: bar ? bar.value : null,
      text: document.getElementById('progress-text').textContent.trim(),
      status: status ? status.textContent.trim() : '',
      statusRole: status ? status.getAttribute('role') : null,
    };
  });
  expect('value reaches the maximum (12)', done.valueNow, done.valueNow === 12);
  expect('visible text shows 100%', done.text, done.text === '100%');
  expect('completion is announced politely',
    [done.status, done.statusRole],
    /complete/i.test(done.status) && done.statusRole === 'status');

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_progress.js .tmp/progress-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_progress.js .tmp/progress.html         # corrected: expect exit 0
```

The baseline must fail the progress-element and value assertions (it has no progress semantics at all); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

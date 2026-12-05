# Verify destructive action confirmation in a real browser

This reference contains a corrected fixture page, a `window.confirm` baseline, and a Playwright script that drives the confirmation with keyboard and mouse. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/confirm.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Deletion confirmation</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  ul { list-style: none; padding: 0; max-width: 360px; }
  li { display: flex; justify-content: space-between; align-items: center; padding: 8px; border-bottom: 1px solid #ddd; }
  li button { font: inherit; padding: 4px 10px; }
  dialog { border: 1px solid #ccc; border-radius: 8px; padding: 20px; max-width: 320px; }
  dialog::backdrop { background: rgba(0,0,0,0.4); }
  .actions { display: flex; gap: 10px; margin-top: 16px; }
  #confirm-delete { background: #b00; color: #fff; border: 0; padding: 8px 14px; border-radius: 6px; }
  #confirm-cancel { font: inherit; padding: 8px 14px; }
</style>
</head>
<body>
<ul id="projects">
  <li data-name="roadmap-q3"><span>roadmap-q3</span><button type="button" class="delete" data-target="roadmap-q3">Delete</button></li>
  <li data-name="site-redesign"><span>site-redesign</span><button type="button" class="delete" data-target="site-redesign">Delete</button></li>
</ul>
<dialog id="confirm-dialog">
  <h2 id="dialog-title">Delete roadmap-q3?</h2>
  <p id="dialog-body">The project and its files will be removed permanently.</p>
  <div class="actions">
    <button type="button" id="confirm-cancel">Cancel</button>
    <button type="button" id="confirm-delete">Delete project</button>
  </div>
</dialog>
<script>
  const dialog = document.getElementById('confirm-dialog');
  const title = document.getElementById('dialog-title');
  let target = null;
  let trigger = null;
  let deletes = 0;

  document.getElementById('projects').addEventListener('click', (event) => {
    const button = event.target.closest('button.delete');
    if (!button) return;
    target = button.dataset.target;
    trigger = button;
    title.textContent = `Delete ${target}?`;
    dialog.showModal();
    document.getElementById('confirm-cancel').focus();
  });

  document.getElementById('confirm-cancel').addEventListener('click', () => dialog.close('cancel'));
  dialog.addEventListener('close', () => { if (trigger) trigger.focus(); });
  document.getElementById('confirm-delete').addEventListener('click', () => {
    deletes += 1;
    document.querySelector(`li[data-name="${target}"]`).remove();
    dialog.close('confirmed');
  });
  window.__deletes = () => deletes;
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/confirm-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>window.confirm deletion</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  ul { list-style: none; padding: 0; max-width: 360px; }
  li { display: flex; justify-content: space-between; align-items: center; padding: 8px; border-bottom: 1px solid #ddd; }
  li button { font: inherit; padding: 4px 10px; }
</style>
</head>
<body>
<ul id="projects">
  <li data-name="roadmap-q3"><span>roadmap-q3</span><button type="button" class="delete" data-target="roadmap-q3">Delete</button></li>
  <li data-name="site-redesign"><span>site-redesign</span><button type="button" class="delete" data-target="site-redesign">Delete</button></li>
</ul>
<script>
  document.getElementById('projects').addEventListener('click', (event) => {
    const button = event.target.closest('button.delete');
    if (!button) return;
    if (window.confirm('Are you sure?')) {
      document.querySelector(`li[data-name="${button.dataset.target}"]`).remove();
    }
  });
  window.__deletes = () => 0;
</script>
</body>
</html>
```

The baseline uses `window.confirm('Are you sure?')`: no target name, no styled context, no control over focus, and in automation the dialog is suppressed (its return value cannot be verified as a deliberate choice).

## Verification script

Extract to `.tmp/verify_confirm.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_confirm.js .tmp/confirm.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_confirm.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  const state = () => page.evaluate(() => ({
    itemCount: document.querySelectorAll('#projects li').length,
    activeId: document.activeElement ? (document.activeElement.id || document.activeElement.tagName) : 'none',
    activeClasses: document.activeElement ? document.activeElement.className : 'none',
    dialogOpen: (() => { const d = document.getElementById('confirm-dialog'); return d ? d.open : false; })(),
    dialogTitle: (() => { const t = document.getElementById('dialog-title'); return t ? t.textContent : ''; })(),
    deletes: window.__deletes ? window.__deletes() : 0,
  }));

  // Open the confirmation
  await page.locator('button.delete').first().click();
  await page.waitForTimeout(150);
  const open = await state();
  expect('a page dialog opens for the destructive action', open.dialogOpen, open.dialogOpen === true);
  expect('the dialog names the target ("Delete roadmap-q3?")', open.dialogTitle,
    /roadmap-q3/.test(open.dialogTitle));
  expect('initial focus is the safe choice (Cancel)', open.activeId, open.activeId === 'confirm-cancel');

  // Enter on the open dialog cancels without deleting
  await page.keyboard.press('Enter');
  await page.waitForTimeout(150);
  const afterEnter = await state();
  expect('Enter on open cancels (dialog closed, item intact)',
    [afterEnter.dialogOpen, afterEnter.itemCount, afterEnter.deletes],
    afterEnter.dialogOpen === false && afterEnter.itemCount === 2 && afterEnter.deletes === 0);

  // Escape also cancels and returns focus to the trigger
  await page.locator('button.delete').first().click();
  await page.waitForTimeout(150);
  await page.keyboard.press('Escape');
  await page.waitForTimeout(150);
  const afterEscape = await state();
  expect('Escape cancels with focus returned to the trigger',
    [afterEscape.dialogOpen, afterEscape.itemCount, afterEscape.activeClasses],
    afterEscape.dialogOpen === false && afterEscape.itemCount === 2 && /delete/.test(afterEscape.activeClasses));

  // Re-open and confirm explicitly: the action runs exactly once (guarded for the baseline, which has no dialog)
  await page.locator('button.delete').first().click();
  await page.waitForTimeout(150);
  const confirmButton = page.locator('#confirm-delete');
  if (await confirmButton.count() === 0) {
    expect('the explicit Delete confirm removes exactly one item', 'no-dialog', false);
  } else {
    await confirmButton.click();
    await page.waitForTimeout(150);
  }
  const afterConfirm = await state();
  expect('the explicit Delete confirm removes exactly one item',
    [afterConfirm.itemCount, afterConfirm.deletes],
    afterConfirm.itemCount === 1 && afterConfirm.deletes === 1);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_confirm.js .tmp/confirm-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_confirm.js .tmp/confirm.html         # corrected: expect exit 0
```

The baseline must fail the dialog assertions (no page dialog opens; `window.confirm` is suppressed in automation and its copy never names the target); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

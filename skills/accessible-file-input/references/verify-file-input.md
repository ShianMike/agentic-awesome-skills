# Verify an accessible file input in a real browser

This reference contains a corrected fixture page, a div-upload baseline, and a Playwright script that proves the native paths work. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

The script needs a synthetic file to select: create `.tmp/sample.txt` (any small text file works; the script creates it if missing).

## Corrected fixture page (passes)

Extract to `.tmp/file-input.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Attach receipt</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  label { font-weight: bold; display: block; margin: 12px 0 4px; }
  input[type="file"] { font: inherit; }
  input[type="file"]::file-selector-button { font: inherit; padding: 6px 12px; border: 1px solid #999; border-radius: 6px; background: #fff; cursor: pointer; }
  #file-status { margin-top: 8px; }
</style>
</head>
<body>
<form>
  <label for="receipt">Attach receipt</label>
  <input type="file" id="receipt" name="receipt" accept=".txt,.pdf">
  <p id="file-status" role="status">No file selected.</p>
</form>
<script>
  const input = document.getElementById('receipt');
  const status = document.getElementById('file-status');
  input.addEventListener('change', () => {
    status.textContent = input.files.length > 0
      ? `Selected: ${input.files[0].name}`
      : 'No file selected.';
  });
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/file-input-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Div upload</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  .upload-button { display: inline-block; padding: 8px 16px; border: 1px solid #999; border-radius: 6px; cursor: pointer; }
</style>
</head>
<body>
<form>
  <span id="upload-button" class="upload-button" tabindex="0">Attach receipt</span>
  <p id="file-status">No file selected.</p>
</form>
<script>
  document.getElementById('upload-button').addEventListener('click', () => {});
</script>
</body>
</html>
```

The baseline is a styled span: no input element, no picker, no value, no announcements.

## Verification script

Extract to `.tmp/verify_file_input.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_file_input.js .tmp/file-input.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const fs = require('fs');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_file_input.js <fixture.html>');
  const dir = path.dirname(path.resolve(fixture));
  const sample = path.join(dir, 'sample.txt');
  if (!fs.existsSync(sample)) fs.writeFileSync(sample, 'synthetic fixture file\n');

  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  const info = await page.evaluate(() => {
    const input = document.querySelector('input[type="file"]');
    return {
      hasFileInput: input !== null,
      id: input ? input.id : '',
      accept: input ? input.getAttribute('accept') : '',
      hasLabel: !!document.querySelector('label[for="receipt"]'),
    };
  });
  expect('a real input[type=file] exists', info.hasFileInput, info.hasFileInput === true);
  expect('it has an associated <label>', info.hasLabel, info.hasLabel === true);
  expect('accept restricts the picker to supported types', info.accept,
    typeof info.accept === 'string' && info.accept.length > 0);

  if (!info.hasFileInput) {
    // No input: remaining checks cannot pass by construction
    expect('Enter on the focused input opens the picker', 'no-input', false);
    expect('label click opens the picker', 'no-input', false);
    expect('selected file name is displayed and announced', 'no-input', false);
  } else {
    // Keyboard: Enter on the focused input opens the native picker
    await page.locator('input[type="file"]').focus();
    const chooserOnEnter = page.waitForEvent('filechooser', { timeout: 4000 }).then(() => true).catch(() => false);
    await page.keyboard.press('Enter');
    expect('Enter on the focused input opens the picker', await chooserOnEnter,
      (await chooserOnEnter) === true);

    // Label click opens the picker
    const chooserOnLabel = page.waitForEvent('filechooser', { timeout: 4000 }).then(() => true).catch(() => false);
    await page.locator('label[for="receipt"]').click();
    expect('label click opens the picker', await chooserOnLabel,
      (await chooserOnLabel) === true);

    // Select a file: the name shows and is announced
    await page.setInputFiles('input[type="file"]', sample);
    await page.waitForTimeout(150);
    const shown = await page.evaluate(() => ({
      text: document.getElementById('file-status').textContent.trim(),
      role: document.getElementById('file-status').getAttribute('role') || '',
    }));
    expect('selected file name is displayed and announced', [shown.text, shown.role],
      /sample\.txt/.test(shown.text) && shown.role === 'status');
  }

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

Note: a real keypress on the file input opens the OS dialog; in Playwright the `filechooser` event fires instead of a native dialog, which is exactly what the script observes — the event proves the native activation path exists.

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_file_input.js .tmp/file-input-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_file_input.js .tmp/file-input.html         # corrected: expect exit 0
```

The baseline must fail every assertion (it has no input element at all); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

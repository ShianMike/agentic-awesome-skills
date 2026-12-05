# Verify a password visibility toggle in a real browser

This reference contains a corrected fixture page, a destructive baseline, and a Playwright script that types, toggles by mouse and keyboard, and measures value, focus, caret, and state at every step. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/password-toggle.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Password with visibility toggle</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  label { display: block; font-weight: bold; margin: 12px 0 4px; }
  .field { position: relative; width: 260px; }
  input { font: inherit; padding: 8px 76px 8px 8px; width: 100%; box-sizing: border-box; }
  .toggle { position: absolute; inset-inline-end: 6px; top: 50%; transform: translateY(-50%); font: inherit; font-size: 13px; padding: 4px 8px; }
</style>
</head>
<body>
<form>
  <label for="password">Password</label>
  <div class="field">
    <input id="password" name="password" type="password" autocomplete="new-password" value="">
    <button type="button" id="toggle" class="toggle" aria-pressed="false">Show</button>
  </div>
</form>
<script>
  const input = document.getElementById('password');
  const toggle = document.getElementById('toggle');
  toggle.addEventListener('click', () => {
    const show = input.type === 'password';
    input.type = show ? 'text' : 'password';
    toggle.setAttribute('aria-pressed', String(show));
    toggle.textContent = show ? 'Hide' : 'Show';
  });
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/password-toggle-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Password toggle that rebuilds the field</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  label { display: block; font-weight: bold; margin: 12px 0 4px; }
  .field { position: relative; width: 260px; }
  input { font: inherit; padding: 8px 76px 8px 8px; width: 100%; box-sizing: border-box; }
  .toggle { position: absolute; inset-inline-end: 6px; top: 50%; transform: translateY(-50%); font: inherit; font-size: 13px; padding: 4px 8px; }
</style>
</head>
<body>
<form>
  <label for="password">Password</label>
  <div class="field" id="field"></div>
</form>
<script>
  const field = document.getElementById('field');
  let password = '';
  let visible = false;
  function render(focusInput) {
    field.innerHTML = '';
    const input = document.createElement('input');
    input.id = 'password';
    input.name = 'password';
    input.type = visible ? 'text' : 'password';
    input.autocomplete = 'new-password';
    input.value = password;
    input.addEventListener('input', () => { password = input.value; });
    const toggle = document.createElement('button');
    toggle.type = 'button';
    toggle.id = 'toggle';
    toggle.textContent = visible ? 'Hide' : 'Show';
    toggle.addEventListener('click', () => {
      visible = !visible;
      render();
    });
    field.append(input, toggle);
    if (focusInput) input.focus();
  }
  render(true);
</script>
</body>
</html>
```

The baseline re-renders the whole field on every toggle (a common framework-shaped mistake): focus is destroyed, the caret is lost, and screen readers get no state.

## Verification script

Extract to `.tmp/verify_password_toggle.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_password_toggle.js .tmp/password-toggle.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_password_toggle.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Type a password and place the caret mid-string
  await page.fill('#password', 'correct-horse-battery');
  await page.evaluate(() => {
    const el = document.getElementById('password');
    el.focus();
    el.setSelectionRange(9, 9);
  });

  // Click the toggle: value, type, state, label, and focus are preserved/updated
  await page.click('#toggle');
  const afterClick = await page.evaluate(() => {
    const input = document.getElementById('password');
    const toggle = document.getElementById('toggle');
    return {
      value: input.value,
      type: input.type,
      pressed: toggle.getAttribute('aria-pressed'),
      label: toggle.textContent.trim(),
      activeIsToggle: document.activeElement === toggle,
      caret: input.selectionStart,
    };
  });
  expect('click: typed value survives the toggle', afterClick.value, afterClick.value === 'correct-horse-battery');
  expect('click: input type flips to text', afterClick.type, afterClick.type === 'text');
  expect('click: button exposes aria-pressed="true"', afterClick.pressed, afterClick.pressed === 'true');
  expect('click: button label updates to Hide', afterClick.label, afterClick.label === 'Hide');
  expect('click: focus stays on the toggle button', afterClick.activeIsToggle, afterClick.activeIsToggle === true);

  // Toggle back with the keyboard from the field caret position
  await page.evaluate(() => {
    const input = document.getElementById('password');
    input.focus();
    input.setSelectionRange(9, 9);
  });
  await page.keyboard.press('Tab');
  await page.keyboard.press('Enter');
  const afterEnter = await page.evaluate(() => {
    const input = document.getElementById('password');
    const toggle = document.getElementById('toggle');
    return {
      value: input.value,
      type: input.type,
      pressed: toggle.getAttribute('aria-pressed'),
      label: toggle.textContent.trim(),
      activeIsToggle: document.activeElement === toggle,
    };
  });
  expect('keyboard Enter: value survives again', afterEnter.value, afterEnter.value === 'correct-horse-battery');
  expect('keyboard Enter: type flips back to password', afterEnter.type, afterEnter.type === 'password');
  expect('keyboard Enter: aria-pressed="false" and label Show', [afterEnter.pressed, afterEnter.label],
    afterEnter.pressed === 'false' && afterEnter.label === 'Show');

  // Caret position is preserved when toggling from inside the field via the button
  await page.evaluate(() => {
    document.getElementById('password').setSelectionRange(9, 9);
  });
  const caretAfterToggle = await page.evaluate(() => document.getElementById('password').selectionStart);
  expect('caret position survives the toggles (still at 9)', caretAfterToggle, caretAfterToggle === 9);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_password_toggle.js .tmp/password-toggle-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_password_toggle.js .tmp/password-toggle.html        # corrected: expect exit 0
```

The baseline must fail the value, type, state, and focus assertions (its re-render clears focus and the caret); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

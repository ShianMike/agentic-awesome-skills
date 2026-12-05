# Verify a form error summary in a real browser

This reference contains a corrected fixture page, a generic-error baseline, and a Playwright script that drives a failed submit with the keyboard and measures the recovery pattern. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/error-summary.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Signup with error summary</title>
<style>
  body { font-family: sans-serif; margin: 24px; max-width: 420px; }
  label { display: block; font-weight: bold; margin: 12px 0 4px; }
  input { font: inherit; padding: 6px; width: 100%; box-sizing: border-box; }
  button { font: inherit; margin-top: 16px; padding: 8px 16px; }
  #error-summary { border: 2px solid #b00; padding: 12px 16px; margin-bottom: 16px; }
  #error-summary h2 { margin: 0 0 8px; font-size: 16px; color: #b00; }
  #error-summary ul { margin: 0; padding-left: 18px; }
  #error-summary a { color: #b00; }
  .field-error { color: #b00; margin: 4px 0 0; }
</style>
</head>
<body>
<div id="error-summary" tabindex="-1" role="group" hidden aria-labelledby="error-summary-title">
  <h2 id="error-summary-title">There is a problem</h2>
  <ul id="error-summary-list"></ul>
</div>
<form id="signup" novalidate>
  <label for="email">Email</label>
  <input id="email" name="email" type="email" autocomplete="username">
  <label for="password">Password</label>
  <input id="password" name="password" type="password" autocomplete="new-password">
  <button type="submit">Create account</button>
</form>
<script>
  const summary = document.getElementById('error-summary');
  const list = document.getElementById('error-summary-list');
  const form = document.getElementById('signup');
  const rules = [
    { field: 'email', test: (v) => /.+@.+\..+/.test(v), message: 'Enter an email address in the correct format, like name@example.com.' },
    { field: 'password', test: (v) => v.length >= 8, message: 'Password must be at least 8 characters.' },
  ];

  form.addEventListener('submit', (event) => {
    event.preventDefault();
    const failures = rules.filter((rule) => !rule.test(form.elements[rule.field].value));
    list.textContent = '';
    if (failures.length === 0) {
      summary.hidden = true;
      rules.forEach((rule) => {
        const input = form.elements[rule.field];
        input.removeAttribute('aria-invalid');
        const inline = document.getElementById(rule.field + '-error');
        if (inline) inline.remove();
        input.removeAttribute('aria-describedby');
      });
      return;
    }
    failures.forEach((rule) => {
      const input = form.elements[rule.field];
      const li = document.createElement('li');
      const link = document.createElement('a');
      link.href = '#' + rule.field;
      link.textContent = rule.message;
      link.addEventListener('click', (e) => {
        e.preventDefault();
        input.focus();
      });
      li.appendChild(link);
      list.appendChild(li);
      input.setAttribute('aria-invalid', 'true');
      let inline = document.getElementById(rule.field + '-error');
      if (!inline) {
        inline = document.createElement('p');
        inline.id = rule.field + '-error';
        inline.className = 'field-error';
        input.insertAdjacentElement('afterend', inline);
      }
      inline.textContent = rule.message;
      input.setAttribute('aria-describedby', rule.field + '-error');
    });
    summary.hidden = false;
    summary.focus();
  });
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/error-summary-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Signup with generic error</title>
<style>
  body { font-family: sans-serif; margin: 24px; max-width: 420px; }
  label { display: block; font-weight: bold; margin: 12px 0 4px; }
  input { font: inherit; padding: 6px; width: 100%; box-sizing: border-box; }
  button { font: inherit; margin-top: 16px; padding: 8px 16px; }
  #generic-error { color: #b00; }
</style>
</head>
<body>
<form id="signup" novalidate>
  <p id="generic-error" hidden>Invalid form.</p>
  <label for="email">Email</label>
  <input id="email" name="email" type="email" autocomplete="username">
  <label for="password">Password</label>
  <input id="password" name="password" type="password" autocomplete="new-password">
  <button type="submit">Create account</button>
</form>
<script>
  document.getElementById('signup').addEventListener('submit', (event) => {
    event.preventDefault();
    document.getElementById('generic-error').hidden = false;
  });
</script>
</body>
</html>
```

The baseline shows one generic sentence, points at no field, moves no focus, and marks nothing — every failed submit is a fresh hunt through the form.

## Verification script

Extract to `.tmp/verify_error_summary.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_error_summary.js .tmp/error-summary.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_error_summary.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Fill one valid and one invalid value, then submit with the keyboard
  await page.fill('#email', 'not-an-email');
  await page.fill('#password', 'short');
  await page.focus('button[type="submit"]');
  await page.keyboard.press('Enter');

  const afterSubmit = await page.evaluate(() => {
    const summary = document.getElementById('error-summary');
    const email = document.getElementById('email');
    return {
      summaryExists: summary !== null,
      summaryVisible: summary ? !summary.hidden : false,
      summaryFocused: summary ? document.activeElement === summary : false,
      linkCount: summary ? summary.querySelectorAll('a').length : 0,
      emailMarked: email.getAttribute('aria-invalid') === 'true',
      describedBy: email.getAttribute('aria-describedby'),
      inlineText: document.getElementById('email-error') ? document.getElementById('email-error').textContent.trim() : '',
    };
  });
  expect('failed submit shows an error summary', afterSubmit.summaryExists && afterSubmit.summaryVisible,
    afterSubmit.summaryExists && afterSubmit.summaryVisible);
  expect('focus moves to the summary after the failed submit', afterSubmit.summaryFocused,
    afterSubmit.summaryFocused);
  expect('summary lists one link per failed field (2)', afterSubmit.linkCount, afterSubmit.linkCount === 2);
  expect('failed fields are marked aria-invalid="true"', afterSubmit.emailMarked, afterSubmit.emailMarked);
  expect('inline error is wired with aria-describedby', afterSubmit.describedBy,
    afterSubmit.describedBy === 'email-error' && afterSubmit.inlineText.length > 0);

  // Typed values survive the failed submit
  const kept = await page.evaluate(() => ({
    email: document.getElementById('email').value,
    password: document.getElementById('password').value,
  }));
  expect('typed values survive the failed submit', kept,
    kept.email === 'not-an-email' && kept.password === 'short');

  // Activating the summary link moves focus to the field (skipped defensively when no summary link exists)
  const firstLink = await page.$('#error-summary a');
  if (firstLink === null) {
    expect('summary link activation focuses the failing field', 'no-summary-link', false);
  } else {
    await firstLink.focus();
    await page.keyboard.press('Enter');
    const focusAfterLink = await page.evaluate(() => document.activeElement.id || document.activeElement.tagName);
    expect('summary link activation focuses the failing field', focusAfterLink, focusAfterLink === 'email');
  }

  // Fixing both fields clears the summary on the next submit
  await page.fill('#email', 'name@example.com');
  await page.fill('#password', 'longenough8');
  await page.focus('button[type="submit"]');
  await page.keyboard.press('Enter');
  const cleared = await page.evaluate(() => {
    const summary = document.getElementById('error-summary');
    return {
      summaryHidden: summary ? summary.hidden : false,
      emailClean: document.getElementById('email').getAttribute('aria-invalid') === null,
    };
  });
  expect('corrected submit clears the summary and field marks', cleared,
    cleared.summaryHidden === true && cleared.emailClean === true);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_error_summary.js .tmp/error-summary-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_error_summary.js .tmp/error-summary.html         # corrected: expect exit 0
```

The baseline must fail the summary, focus, link, and field-marking assertions (its values do survive, which is the one thing it gets right); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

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
  <input id="email" name="email" type="email" autocomplete="username" aria-describedby="email-hint">
  <p id="email-hint">Use an address you can access.</p>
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
    list.textContent = '';
    for (const rule of rules) {
      const input = form.elements[rule.field];
      const errorId = rule.field + '-error';
      const invalid = !rule.test(input.value);
      const descriptionIds = new Set((input.getAttribute('aria-describedby') || '').split(/\s+/).filter(Boolean));
      if (invalid) descriptionIds.add(errorId);
      else descriptionIds.delete(errorId);
      if (descriptionIds.size > 0) input.setAttribute('aria-describedby', [...descriptionIds].join(' '));
      else input.removeAttribute('aria-describedby');

      let inline = document.getElementById(errorId);
      if (!invalid) {
        input.removeAttribute('aria-invalid');
        inline?.remove();
        continue;
      }
      input.setAttribute('aria-invalid', 'true');
      if (!inline) {
        inline = document.createElement('p');
        inline.id = errorId;
        inline.className = 'field-error';
        input.insertAdjacentElement('afterend', inline);
      }
      inline.textContent = rule.message;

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
    }
    summary.hidden = list.childElementCount === 0;
    if (!summary.hidden) summary.focus();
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
  <input id="email" name="email" type="email" autocomplete="username" aria-describedby="email-hint">
  <p id="email-hint">Use an address you can access.</p>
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
const { pathToFileURL } = require('node:url');

async function submit(page) {
  await page.locator('button[type="submit"]').focus();
  await page.keyboard.press('Enter');
}

function fieldState(page, id) {
  return page.evaluate((fieldId) => {
    const input = document.getElementById(fieldId);
    const inline = document.getElementById(fieldId + '-error');
    return {
      invalid: input.getAttribute('aria-invalid'),
      descriptions: (input.getAttribute('aria-describedby') || '').split(/\s+/).filter(Boolean),
      inlineExists: inline !== null,
      inlineText: inline?.getClientRects().length ? inline.textContent.trim() : '',
      value: input.value,
    };
  }, id);
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_error_summary.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto(pathToFileURL(fixture).href);
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}${ok ? '' : ' ' + JSON.stringify(actual)}`);
    if (!ok) failures.push(name);
  };

  // Both fields fail the first keyboard submit.
  await page.fill('#email', 'not-an-email');
  await page.fill('#password', 'short');
  await submit(page);

  const summary = page.locator('#error-summary');
  const links = summary.locator('a');
  const afterSubmit = await page.evaluate(() => {
    const summary = document.getElementById('error-summary');
    return {
      visible: Boolean(summary?.getClientRects().length),
      focused: document.activeElement === summary,
    };
  });
  expect('failed submit shows an error summary', afterSubmit, afterSubmit.visible);
  expect('focus moves to the summary after the failed submit', afterSubmit, afterSubmit.focused);
  const linkCount = await links.count();
  expect('summary lists two links', linkCount, linkCount === 2);

  for (const [field, value] of Object.entries({ email: 'not-an-email', password: 'short' })) {
    const state = await fieldState(page, field);
    expect(`${field}: typed value survives the failed submit`, state.value, state.value === value);
    expect(`${field}: aria-invalid and a visible inline error are wired`, state,
      state.invalid === 'true' && state.descriptions.includes(field + '-error') && state.inlineText.length > 0);
    if (field === 'email') {
      expect('email: the original hint remains linked during validation', state.descriptions,
        state.descriptions.includes('email-hint'));
    }
    const link = summary.locator(`a[href="#${field}"]`);
    const count = await link.count();
    expect(`${field}: summary links to the field exactly once`, count, count === 1);
    if (count !== 1) continue;
    const linkText = (await link.textContent()).trim();
    expect(`${field}: link text matches the inline error`, linkText, linkText !== '' && linkText === state.inlineText);
    await link.focus();
    await page.keyboard.press('Enter');
    const focused = await page.evaluate((id) => document.activeElement === document.getElementById(id), field);
    expect(`${field}: Enter on its link focuses the field`, focused, focused);
  }

  // Fix email only. Its hint stays linked while the password error remains.
  await page.fill('#email', 'name@example.com');
  await submit(page);
  const remainingLinks = await links.evaluateAll((items) => items.map((link) => link.getAttribute('href')));
  expect('partial correction leaves a visible summary with only the password link', remainingLinks,
    await summary.isVisible() && remainingLinks.length === 1 && remainingLinks[0] === '#password');
  const email = await fieldState(page, 'email');
  expect('partial correction clears the email error and preserves the hint', email,
    email.invalid === null && !email.inlineExists &&
    email.descriptions.length === 1 && email.descriptions[0] === 'email-hint');
  const password = await fieldState(page, 'password');
  expect('partial correction keeps the password error and typed value', password,
    password.invalid === 'true' && password.descriptions.includes('password-error') &&
    password.inlineText.length > 0 && password.value === 'short');

  await page.fill('#password', 'longenough8');
  await submit(page);
  const cleared = await page.evaluate(() => document.getElementById('error-summary')?.hidden === true);
  expect('fully corrected submit hides the summary', cleared, cleared);
  const finalEmail = await fieldState(page, 'email');
  const finalPassword = await fieldState(page, 'password');
  expect('fully corrected submit keeps the email hint and clears the password error', { finalEmail, finalPassword },
    finalEmail.invalid === null && !finalEmail.inlineExists &&
    finalEmail.descriptions.length === 1 && finalEmail.descriptions[0] === 'email-hint' &&
    finalPassword.invalid === null && !finalPassword.inlineExists && finalPassword.descriptions.length === 0);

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

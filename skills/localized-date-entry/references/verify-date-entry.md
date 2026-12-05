# Verify locale-aware typed date entry in a real browser

This reference contains a corrected fixture page, a naive baseline that fails, and a Playwright script that measures the behavior in `de-DE`, `en-US`, and `ja-JP` contexts. Extract each fenced block, run the script twice, and require the baseline run to fail and the corrected run to pass.

## Corrected fixture page (passes)

Extract to `.tmp/date-entry.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Localized date entry</title>
<style>
  body { font-family: sans-serif; margin: 16px; }
  label { display: block; font-weight: bold; margin-bottom: 4px; }
  input { font: inherit; padding: 4px; }
  button { font: inherit; margin-left: 8px; }
  #dob-error { color: #b00; margin: 4px 0 0; }
  #result { margin-top: 8px; }
</style>
</head>
<body>
<main>
<form id="dob-form" novalidate>
  <label for="dob">Date of birth</label>
  <input id="dob" name="dob" inputmode="numeric" autocomplete="off" aria-describedby="dob-error">
  <button type="submit">Save</button>
  <p id="dob-error" role="alert" hidden></p>
  <p id="result" aria-live="polite"></p>
</form>
</main>
<script>
  const locale = navigator.language || 'en-US';
  const fmt = new Intl.DateTimeFormat(locale, { year: 'numeric', month: 'numeric', day: 'numeric' });
  const parts = fmt.formatToParts(new Date(Date.UTC(1999, 11, 31)));
  const escapeRe = (s) => s.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');

  const placeholder = parts
    .map((p) => p.type === 'literal' ? p.value : (p.type === 'day' ? 'DD' : p.type === 'month' ? 'MM' : 'YYYY'))
    .join('');
  const regex = new RegExp('^' + parts
    .map((p) => p.type === 'literal' ? escapeRe(p.value) : (p.type === 'year' ? '(\\d{4})' : '(\\d{1,2})'))
    .join('') + '$');

  const input = document.getElementById('dob');
  const error = document.getElementById('dob-error');
  const result = document.getElementById('result');
  input.setAttribute('placeholder', placeholder);
  const sample = fmt.format(new Date(Date.UTC(2026, 1, 13)));

  function parseDate(value) {
    const match = regex.exec(value.trim());
    if (!match) return null;
    const fields = {};
    let group = 1;
    parts.forEach((p) => { if (p.type !== 'literal') fields[p.type] = parseInt(match[group++], 10); });
    const { year, month, day } = fields;
    if (month < 1 || month > 12) return null;
    const daysInMonth = new Date(Date.UTC(year, month, 0)).getUTCDate();
    if (day < 1 || day > daysInMonth) return null;
    return `${String(year).padStart(4, '0')}-${String(month).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
  }

  document.getElementById('dob-form').addEventListener('submit', (event) => {
    event.preventDefault();
    const parsed = parseDate(input.value);
    if (parsed === null) {
      error.textContent = `Enter a real date in this format, e.g. ${sample}.`;
      error.hidden = false;
      input.setAttribute('aria-invalid', 'true');
      result.textContent = '';
    } else {
      error.hidden = true;
      error.textContent = '';
      input.removeAttribute('aria-invalid');
      result.textContent = parsed;
    }
  });
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/date-entry-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Naive date entry</title>
<style>
  body { font-family: sans-serif; margin: 16px; }
  label { display: block; font-weight: bold; margin-bottom: 4px; }
  input { font: inherit; padding: 4px; }
  button { font: inherit; margin-left: 8px; }
  #dob-error { color: #b00; margin: 4px 0 0; }
  #result { margin-top: 8px; }
</style>
</head>
<body>
<main>
<form id="dob-form" novalidate>
  <label for="dob">Date of birth</label>
  <input id="dob" name="dob" inputmode="numeric" autocomplete="off" placeholder="mm/dd/yyyy" aria-describedby="dob-error">
  <button type="submit">Save</button>
  <p id="dob-error" role="alert" hidden>Invalid date</p>
  <p id="result" aria-live="polite"></p>
</form>
</main>
<script>
  const input = document.getElementById('dob');
  const error = document.getElementById('dob-error');
  const result = document.getElementById('result');
  document.getElementById('dob-form').addEventListener('submit', (event) => {
    event.preventDefault();
    const parsed = new Date(input.value);
    if (isNaN(parsed.getTime())) {
      error.hidden = false;
      input.setAttribute('aria-invalid', 'true');
      result.textContent = '';
    } else {
      error.hidden = true;
      input.removeAttribute('aria-invalid');
      result.textContent = parsed.toISOString().slice(0, 10);
    }
  });
</script>
</body>
</html>
```

The naive version hardcodes a US placeholder for every locale and parses with `new Date(value)`, which returns `Invalid Date` for a valid German `13.02.2026` and silently accepts whatever the engine happens to coerce elsewhere.

## Verification script

Extract to `.tmp/verify_date_entry.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_date_entry.js .tmp/date-entry.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function runPage(browser, locale, fixture, submitCase) {
  const context = await browser.newContext({ locale });
  const page = await context.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} [${locale}] ${name}`);
    if (!ok) failures.push(`${locale}: ${name}`);
  };

  const placeholder = await page.getAttribute('#dob', 'placeholder');
  expect(`placeholder matches the locale order`, placeholder, submitCase.placeholder === placeholder);

  for (const valid of submitCase.valid) {
    await page.fill('#dob', valid.input);
    await page.click('button[type="submit"]');
    const state = await page.evaluate(() => ({
      result: document.getElementById('result').textContent,
      errorHidden: document.getElementById('dob-error').hidden,
    }));
    expect(`accepts ${JSON.stringify(valid.input)} as ${valid.iso}`, state,
      state.result === valid.iso && state.errorHidden === true);
  }

  for (const invalid of submitCase.invalid) {
    await page.fill('#dob', invalid);
    await page.click('button[type="submit"]');
    const state = await page.evaluate(() => ({
      errorHidden: document.getElementById('dob-error').hidden,
      errorText: document.getElementById('dob-error').textContent.trim(),
      ariaInvalid: document.getElementById('dob').getAttribute('aria-invalid'),
      describedBy: document.getElementById('dob').getAttribute('aria-describedby'),
      resultCleared: document.getElementById('result').textContent === '',
    }));
    expect(`rejects ${JSON.stringify(invalid)} with an announced error`, state,
      state.errorHidden === false && state.ariaInvalid === 'true' &&
      state.describedBy === 'dob-error' && state.errorText.length > 0 && state.resultCleared);
  }

  await context.close();
  return failures;
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_date_entry.js <fixture.html>');
  const cases = {
    'de-DE': {
      placeholder: 'DD.MM.YYYY',
      valid: [{ input: '13.02.2026', iso: '2026-02-13' }],
      invalid: ['31.02.2026', '02/13/2026'],
    },
    'en-US': {
      placeholder: 'MM/DD/YYYY',
      valid: [{ input: '02/13/2026', iso: '2026-02-13' }],
      invalid: ['13/02/2026', '04/31/2026'],
    },
    'ja-JP': {
      placeholder: 'YYYY/MM/DD',
      valid: [{ input: '2026/2/13', iso: '2026-02-13' }],
      invalid: ['2026/13/02', '2026/2/30'],
    },
  };
  const browser = await chromium.launch();
  const failures = [];
  for (const [locale, submitCase] of Object.entries(cases)) {
    failures.push(...await runPage(browser, locale, fixture, submitCase));
  }
  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_date_entry.js .tmp/date-entry-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_date_entry.js .tmp/date-entry.html          # corrected: expect exit 0
```

The baseline must fail at least the German placeholder and the German valid-date acceptance; the corrected page must pass every check in all three locales. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

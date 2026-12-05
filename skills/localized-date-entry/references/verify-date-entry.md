# Verify locale-aware typed date entry in a real browser

This reference contains a corrected fixture page, a naive baseline that fails, and a Playwright script that switches the application's active locale among `en-US`, `de-DE`, and `ja-JP` in the same US-English browser context. Extract each fenced block, run the script twice, and require the baseline run to fail and the corrected run to pass.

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
  <label for="app-locale">Date format locale</label>
  <select id="app-locale">
    <option value="en-US">English (US)</option>
    <option value="de-DE">German (Germany)</option>
    <option value="ja-JP">Japanese (Japan)</option>
  </select>
  <label for="dob">Date of birth</label>
  <input id="dob" name="dob" inputmode="numeric" autocomplete="off" aria-describedby="dob-error">
  <button type="submit">Save</button>
  <p id="dob-error" role="alert" hidden></p>
  <p id="result" aria-live="polite"></p>
</form>
</main>
<script>
  const localePicker = document.getElementById('app-locale');
  const input = document.getElementById('dob');
  const error = document.getElementById('dob-error');
  const result = document.getElementById('result');
  const escapeRe = (s) => s.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  const placeholders = { day: 'DD', month: 'MM', year: 'YYYY' };
  let pattern;

  function datePattern(locale) {
    const format = new Intl.DateTimeFormat(locale, {
      year: 'numeric', month: 'numeric', day: 'numeric',
      calendar: 'gregory', numberingSystem: 'latn', timeZone: 'UTC',
    });
    const sampleDate = new Date(Date.UTC(2026, 1, 13));
    const parts = format.formatToParts(sampleDate);
    const placeholder = parts
      .map((part) => part.type === 'literal' ? part.value : placeholders[part.type])
      .join('');
    const regex = new RegExp('^' + parts.map((part) =>
      part.type === 'literal' ? escapeRe(part.value) : (part.type === 'year' ? '(\\d{4})' : '(\\d{1,2})')
    ).join('') + '$');
    return { parts, placeholder, regex, sample: format.format(sampleDate) };
  }

  function showError(message) {
    error.textContent = message;
    error.hidden = message === '';
    if (message) input.setAttribute('aria-invalid', 'true');
    else input.removeAttribute('aria-invalid');
  }

  function updateLocale() {
    pattern = datePattern(localePicker.value);
    input.placeholder = pattern.placeholder;
    showError('');
    result.textContent = '';
  }

  localePicker.addEventListener('change', updateLocale);
  updateLocale();

  function parseDate(value) {
    const { regex, parts } = pattern;
    const match = regex.exec(value.trim());
    if (!match) return null;
    const fields = {};
    let group = 1;
    parts.forEach((p) => { if (p.type !== 'literal') fields[p.type] = parseInt(match[group++], 10); });
    const { year, month, day } = fields;
    if (year < 1 || month < 1 || month > 12) return null;
    const monthEnd = new Date(0);
    monthEnd.setUTCFullYear(year, month, 0);
    if (day < 1 || day > monthEnd.getUTCDate()) return null;
    return `${String(year).padStart(4, '0')}-${String(month).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
  }

  document.getElementById('dob-form').addEventListener('submit', (event) => {
    event.preventDefault();
    const parsed = parseDate(input.value);
    showError(parsed === null ? `Enter a real date in this format, e.g. ${pattern.sample}.` : '');
    result.textContent = parsed ?? '';
  });
</script>
</body>
</html>
```

Changing the locale keeps the typed text and clears the prior result and error. The next submit validates the text with the new pattern.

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
  <label for="app-locale">Date format locale</label>
  <select id="app-locale">
    <option value="en-US">English (US)</option>
    <option value="de-DE">German (Germany)</option>
    <option value="ja-JP">Japanese (Japan)</option>
  </select>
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
const { pathToFileURL } = require('node:url');

function readState(page) {
  return page.evaluate(() => {
    const input = document.getElementById('dob');
    const error = document.getElementById('dob-error');
    return {
      value: input.value,
      placeholder: input.placeholder,
      result: document.getElementById('result').textContent,
      errorHidden: error.hidden,
      errorText: error.textContent.trim(),
      errorRole: error.getAttribute('role'),
      ariaInvalid: input.getAttribute('aria-invalid'),
      describedBy: input.getAttribute('aria-describedby'),
    };
  });
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_date_entry.js <fixture.html>');
  const cases = {
    'en-US': {
      placeholder: 'MM/DD/YYYY',
      sample: '2/13/2026',
      valid: [
        { input: '02/13/2026', iso: '2026-02-13' },
        { input: '01/01/0001', iso: '0001-01-01' },
        { input: '02/29/0004', iso: '0004-02-29' },
      ],
      invalid: ['01/01/0000', '13/02/2026', '04/31/2026', '02/29/2025'],
    },
    'de-DE': {
      placeholder: 'DD.MM.YYYY',
      sample: '13.2.2026',
      valid: [{ input: '13.02.2026', iso: '2026-02-13' }],
      invalid: ['31.02.2026', '02/13/2026'],
    },
    'ja-JP': {
      placeholder: 'YYYY/MM/DD',
      sample: '2026/2/13',
      valid: [{ input: '2026/2/13', iso: '2026-02-13' }],
      invalid: ['2026/13/02', '2026/2/30'],
    },
  };
  const browser = await chromium.launch();
  const context = await browser.newContext({ locale: 'en-US', timezoneId: 'America/Los_Angeles' });
  const page = await context.newPage();
  await page.goto(pathToFileURL(fixture).href);
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}${ok ? '' : ' ' + JSON.stringify(actual)}`);
    if (!ok) failures.push(name);
  };
  const browserLocale = await page.evaluate(() => navigator.language);
  expect('browser locale is en-US throughout', browserLocale, browserLocale === 'en-US');

  for (const [locale, submitCase] of Object.entries(cases)) {
    const before = await readState(page);
    await page.selectOption('#app-locale', locale);
    const switched = await readState(page);
    expect(`[${locale}] placeholder reflects the active app locale`, switched.placeholder,
      switched.placeholder === submitCase.placeholder);
    expect(`[${locale}] switching preserves the input and clears the prior validation result`, switched,
      switched.value === before.value && switched.result === '' && switched.errorHidden && switched.ariaInvalid === null);

    for (const valid of submitCase.valid) {
      await page.fill('#dob', valid.input);
      await page.click('button[type="submit"]');
      const state = await readState(page);
      expect(`[${locale}] accepts ${JSON.stringify(valid.input)} as ${valid.iso}`, state,
        state.result === valid.iso && state.errorHidden && state.ariaInvalid === null);
    }

    for (const invalid of submitCase.invalid) {
      await page.fill('#dob', invalid);
      await page.click('button[type="submit"]');
      const state = await readState(page);
      expect(`[${locale}] rejects ${JSON.stringify(invalid)} with a linked alert`, state,
        !state.errorHidden && state.errorRole === 'alert' && state.ariaInvalid === 'true' &&
        state.describedBy === 'dob-error' && state.errorText.includes(submitCase.sample) && state.result === '');
    }
  }
  await context.close();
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

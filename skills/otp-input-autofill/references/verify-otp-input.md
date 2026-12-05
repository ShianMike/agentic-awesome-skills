# Verify OTP input paste and autofill wiring in a real browser

This reference contains a corrected fixture page, a six-box baseline, and a Playwright script that pastes a 6-digit code into each and measures what is captured. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/otp.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Enter the code</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  label { display: block; font-weight: bold; margin: 12px 0 4px; }
  #otp {
    font-family: monospace;
    font-size: 24px;
    letter-spacing: 12px;
    width: 260px;
    padding: 8px 0 8px 12px;
    border: 1px solid #999;
    border-radius: 6px;
  }
</style>
</head>
<body>
<form>
  <label for="otp">Enter the 6-digit code</label>
  <input id="otp" name="otp" type="text" inputmode="numeric" autocomplete="one-time-code" maxlength="6" pattern="[0-9]{6}">
</form>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/otp-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Six boxes</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  label { display: block; font-weight: bold; margin: 12px 0 4px; }
  .box { width: 42px; height: 48px; font-size: 24px; text-align: center; margin-right: 8px; }
</style>
</head>
<body>
<form>
  <label for="box-1">Enter the 6-digit code</label>
  <input class="box" id="box-1" type="text" maxlength="1" inputmode="numeric">
  <input class="box" id="box-2" type="text" maxlength="1">
  <input class="box" id="box-3" type="text" maxlength="1">
  <input class="box" id="box-4" type="text" maxlength="1">
  <input class="box" id="box-5" type="text" maxlength="1">
  <input class="box" id="box-6" type="text" maxlength="1">
</form>
</body>
</html>
```

Pasting `123456` into the first box captures `1` and silently discards the rest; five boxes have no label at all and none carries the autofill token.

## Verification script

Extract to `.tmp/verify_otp.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_otp.js .tmp/otp.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_otp.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  const CODE = '482913';

  const wiring = await page.evaluate(() => {
    const single = document.getElementById('otp');
    if (single) {
      return {
        shape: 'single',
        autocomplete: single.getAttribute('autocomplete') || '',
        inputmode: single.getAttribute('inputmode') || '',
        maxlength: single.getAttribute('maxlength') || '',
        hasLabel: !!document.querySelector('label[for="otp"]'),
      };
    }
    const boxes = Array.from(document.querySelectorAll('input[maxlength="1"]'));
    return {
      shape: 'boxes',
      boxCount: boxes.length,
      autocomplete: boxes[0] ? boxes[0].getAttribute('autocomplete') || '' : '',
      inputmode: boxes[0] ? boxes[0].getAttribute('inputmode') || '' : '',
      labeledBoxes: boxes.filter((b) => document.querySelector(`label[for="${b.id}"]`)).length,
    };
  });

  if (wiring.shape === 'single') {
    expect('the code field is one input', wiring.shape, wiring.shape === 'single');
    expect('autocomplete="one-time-code" is set for SMS autofill', wiring.autocomplete,
      wiring.autocomplete === 'one-time-code');
    expect('inputmode="numeric" is set for mobile keyboards', wiring.inputmode,
      wiring.inputmode === 'numeric');
    expect('the input has a real label', wiring.hasLabel, wiring.hasLabel === true);

    await page.fill('#otp', CODE);
    const captured = await page.evaluate(() => document.getElementById('otp').value);
    expect(`pasting the code captures all 6 digits (got "${captured}")`, captured,
      captured === CODE);
  } else {
    expect('the code field is one input', `shape: ${wiring.shape} (${wiring.boxCount} boxes)`, false);
    expect('autocomplete="one-time-code" is set for SMS autofill', wiring.autocomplete, false);
    expect('inputmode="numeric" is set for mobile keyboards', wiring.inputmode,
      wiring.inputmode === 'numeric' && wiring.labeledBoxes === wiring.boxCount);
    await page.fill('#box-1', CODE);
    const captured = await page.evaluate(() => document.getElementById('box-1').value);
    expect(`pasting the code captures all 6 digits (got "${captured}")`, captured,
      captured === CODE);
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
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_otp.js .tmp/otp-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_otp.js .tmp/otp.html        # corrected: expect exit 0
```

The baseline must fail the shape, autofill, and capture assertions (its first box holds one digit and the rest of the paste is lost); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

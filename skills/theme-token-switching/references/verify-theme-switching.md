# Verify single-mechanism theme switching in a real browser

This reference contains a corrected fixture page, a dual-mechanism baseline, and a Playwright script that measures the theme tokens, `color-scheme`, contrast, and the toggle's authority under an emulated dark OS. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/theme-switch.html`:

```html
<!doctype html>
<html lang="en" data-theme="light">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Single-mechanism theme</title>
<style>
  :root {
    --bg: #ffffff;
    --fg: #1a1a1a;
    color-scheme: light;
  }
  [data-theme="dark"] {
    --bg: #14141a;
    --fg: #f0f0f2;
    color-scheme: dark;
  }
  body { font-family: sans-serif; margin: 24px; background: var(--bg); color: var(--fg); }
  #theme-toggle { font: inherit; padding: 6px 12px; }
</style>
</head>
<body>
<main>
  <p>Dashboard content in the current theme.</p>
  <button type="button" id="theme-toggle" aria-pressed="false">Dark theme</button>
</main>
<script>
  const root = document.documentElement;
  const toggle = document.getElementById('theme-toggle');
  const prefersDark = window.matchMedia('(prefers-color-scheme: dark)');
  root.setAttribute('data-theme', prefersDark.matches ? 'dark' : 'light');
  function apply(theme) {
    root.setAttribute('data-theme', theme);
    toggle.setAttribute('aria-pressed', String(theme === 'dark'));
  }
  apply(root.getAttribute('data-theme'));
  toggle.addEventListener('click', () => {
    apply(root.getAttribute('data-theme') === 'dark' ? 'light' : 'dark');
  });
</script>
</body>
</html>
```

The OS preference sets the attribute once at load, the toggle is authoritative afterwards, and `color-scheme` follows the same selectors as the tokens. The button keeps the accessible name “Dark theme” in both states, with `aria-pressed` indicating whether dark theme is active.

## Naive baseline page (fails)

Extract to `.tmp/theme-switch-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Dual-mechanism theme</title>
<style>
  :root {
    --bg: #ffffff;
    --fg: #1a1a1a;
    color-scheme: light;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #14141a;
      --fg: #f0f0f2;
      color-scheme: dark;
    }
  }
  html.dark {
    --bg: #14141a;
    --fg: #f0f0f2;
    color-scheme: dark;
  }
  body { font-family: sans-serif; margin: 24px; background: var(--bg); color: var(--fg); }
  #theme-toggle { font: inherit; padding: 6px 12px; }
</style>
</head>
<body>
<main>
  <p>Dashboard content in the current theme.</p>
  <button type="button" id="theme-toggle" aria-pressed="false">Dark theme</button>
</main>
<script>
  const root = document.documentElement;
  const toggle = document.getElementById('theme-toggle');
  function apply(theme) {
    root.classList.toggle('dark', theme === 'dark');
    toggle.setAttribute('aria-pressed', String(theme === 'dark'));
  }
  apply(window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
  toggle.addEventListener('click', () => {
    apply(root.classList.contains('dark') ? 'light' : 'dark');
  });
</script>
</body>
</html>
```

Tokens live under both the media query and the class: on a dark-configured OS the media query keeps the page dark even after the user removes the class, so the light toggle silently does nothing.

## Verification script

Extract to `.tmp/verify_theme.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_theme.js .tmp/theme-switch.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function state(page) {
  const styles = await page.evaluate(() => {
    const body = getComputedStyle(document.body);
    const root = getComputedStyle(document.documentElement);
    const fg = body.color.match(/\d+/g).map(Number);
    const bg = body.backgroundColor.match(/\d+/g).map(Number);
    const relLuminance = (c) => {
      const [r, g, b] = c.map((v) => {
        const s = v / 255;
        return s <= 0.03928 ? s / 12.92 : Math.pow((s + 0.055) / 1.055, 2.4);
      });
      return 0.2126 * r + 0.7152 * g + 0.0722 * b;
    };
    const l1 = relLuminance(fg);
    const l2 = relLuminance(bg);
    return {
      bg: body.backgroundColor,
      colorScheme: root.colorScheme,
      contrast: ((Math.max(l1, l2) + 0.05) / (Math.min(l1, l2) + 0.05)).toFixed(2),
      ariaPressed: document.getElementById('theme-toggle').getAttribute('aria-pressed'),
    };
  });
  const darkToggle = page.locator('#theme-toggle')
    .and(page.getByRole('button', { name: 'Dark theme', exact: true }));
  return { ...styles, darkToggleNamed: await darkToggle.count() === 1 };
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_theme.js <fixture.html>');
  const browser = await chromium.launch();
  const context = await browser.newContext({ colorScheme: 'dark', viewport: { width: 480, height: 400 } });
  const page = await context.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // First load under a dark OS: dark tokens honored once
  const initial = await state(page);
  expect('dark OS: initial render uses dark tokens', initial.bg, initial.bg === 'rgb(20, 20, 26)');
  expect('dark OS: color-scheme is dark', initial.colorScheme, initial.colorScheme === 'dark');
  expect('dark OS: the Dark theme button is pressed', initial,
    initial.darkToggleNamed && initial.ariaPressed === 'true');
  expect(`dark OS: text contrast passes AA (${initial.contrast}:1)`, initial.contrast,
    parseFloat(initial.contrast) >= 4.5);

  // The user's toggle is authoritative: switch to light under the dark OS
  await page.click('#theme-toggle');
  const light = await state(page);
  expect('toggle: switches to light tokens under a dark OS', light.bg, light.bg === 'rgb(255, 255, 255)');
  expect('toggle: color-scheme follows to light', light.colorScheme, light.colorScheme === 'light');
  expect('toggle: the Dark theme button is unpressed', light,
    light.darkToggleNamed && light.ariaPressed === 'false');
  expect(`after toggle: rendered text contrast passes AA (${light.contrast}:1)`, light.contrast,
    parseFloat(light.contrast) >= 4.5);

  // Toggle back to dark still works
  await page.click('#theme-toggle');
  const darkAgain = await state(page);
  expect('toggle: returns to dark tokens on the second click', darkAgain.bg,
    darkAgain.bg === 'rgb(20, 20, 26)');
  expect('toggle: the Dark theme button is pressed again', darkAgain,
    darkAgain.darkToggleNamed && darkAgain.ariaPressed === 'true');

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_theme.js .tmp/theme-switch-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_theme.js .tmp/theme-switch.html         # corrected: expect exit 0
```

The baseline must fail the light-token assertions: under a dark OS the media query keeps the page dark after the toggle removes the class, so the user's choice is ignored. The corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

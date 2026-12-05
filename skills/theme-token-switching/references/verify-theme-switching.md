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

Extract to `.tmp/verify_theme.js` and run with Playwright 1.34 or later and local Chromium. The script uses `locator.and()`, introduced in Playwright 1.34. See the commands below for both fixtures.

The contrast check measures the fixture's body text and flat sRGB backgrounds. A translucent body background is composited over an opaque root background. The check reports incomplete if it cannot determine an opaque sRGB backdrop or if either layer uses background images, group opacity, blending, or filters. For a project page, identify the actual layers behind the text before applying a contrast calculation.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function state(page) {
  const styles = await page.evaluate(() => {
    const body = getComputedStyle(document.body);
    const root = getComputedStyle(document.documentElement);
    const rgba = (value) => {
      const match = /^rgba?\(([\d.]+),\s*([\d.]+),\s*([\d.]+)(?:,\s*([\d.]+))?\)$/.exec(value);
      if (!match) return null;
      const [, red, green, blue, alpha = '1'] = match;
      return [red, green, blue, alpha].map(Number);
    };
    const over = ([red, green, blue, alpha], backdrop) =>
      [red, green, blue].map((channel, i) => channel * alpha + backdrop[i] * (1 - alpha));
    const flat = [body, root].every((style) =>
      style.backgroundImage === 'none' &&
      style.opacity === '1' &&
      style.mixBlendMode === 'normal' &&
      style.filter === 'none' &&
      style.backdropFilter === 'none');
    const bodyBackground = rgba(body.backgroundColor);
    const rootBackground = rgba(root.backgroundColor);
    const text = rgba(body.color);
    let background = null;
    if (flat && bodyBackground) {
      if (bodyBackground[3] === 1) {
        background = bodyBackground.slice(0, 3);
      } else if (rootBackground?.[3] === 1) {
        background = over(bodyBackground, rootBackground);
      }
    }
    const relLuminance = (c) => {
      const [r, g, b] = c.map((v) => {
        const s = v / 255;
        return s <= 0.04045 ? s / 12.92 : Math.pow((s + 0.055) / 1.055, 2.4);
      });
      return 0.2126 * r + 0.7152 * g + 0.0722 * b;
    };
    let contrast = null;
    if (background && text) {
      const l1 = relLuminance(over(text, background));
      const l2 = relLuminance(background);
      contrast = (Math.max(l1, l2) + 0.05) / (Math.min(l1, l2) + 0.05);
    }
    return {
      background,
      colorScheme: root.colorScheme,
      contrast,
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
  const expectContrast = (label, contrast) => {
    const display = contrast === null ? 'incomplete' : contrast.toFixed(2) + ':1';
    expect(label + ': text contrast ' + display + ' (AA threshold 4.5:1)', contrast,
      contrast !== null && contrast >= 4.5);
  };

  // First load under a dark OS: dark tokens honored once
  const initial = await state(page);
  expect('dark OS: initial render uses dark tokens', initial.background, initial.background?.join(',') === '20,20,26');
  expect('dark OS: color-scheme is dark', initial.colorScheme, initial.colorScheme === 'dark');
  expect('dark OS: the Dark theme button is pressed', initial,
    initial.darkToggleNamed && initial.ariaPressed === 'true');
  expectContrast('dark OS', initial.contrast);

  // The user's toggle is authoritative: switch to light under the dark OS
  await page.click('#theme-toggle');
  const light = await state(page);
  expect('toggle: switches to light tokens under a dark OS', light.background, light.background?.join(',') === '255,255,255');
  expect('toggle: color-scheme follows to light', light.colorScheme, light.colorScheme === 'light');
  expect('toggle: the Dark theme button is unpressed', light,
    light.darkToggleNamed && light.ariaPressed === 'false');
  expectContrast('after toggle', light.contrast);

  // Toggle back to dark still works
  await page.click('#theme-toggle');
  const darkAgain = await state(page);
  expect('toggle: returns to dark tokens on the second click', darkAgain.background,
    darkAgain.background?.join(',') === '20,20,26');
  expect('toggle: color-scheme returns to dark', darkAgain.colorScheme, darkAgain.colorScheme === 'dark');
  expect('toggle: the Dark theme button is pressed again', darkAgain,
    darkAgain.darkToggleNamed && darkAgain.ariaPressed === 'true');
  expectContrast('second toggle', darkAgain.contrast);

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

The baseline must fail the light-token assertions. Under a dark OS the media query keeps the page dark after the toggle removes the class. The corrected page must pass every check.

To check transparency, give the root the theme's `--bg` color and make the body background transparent. The corrected fixture should still pass. Change the dark theme to white text on a white root with a transparent body and check that the contrast assertion reports 1.00:1 and fails.

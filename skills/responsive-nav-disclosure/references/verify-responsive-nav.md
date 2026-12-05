# Verify a responsive navigation disclosure in a real browser

This reference contains a naive baseline page, a corrected disclosure page, and a Playwright script that measures the disclosure behavior at 375px and 1280px. Extract each fenced block with the fixture extractor or copy it by hand, then run the script twice: the baseline run must fail and the corrected run must pass.

## Naive baseline page (fails)

Extract to `.tmp/nav-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Naive nav</title>
<style>
  * { box-sizing: border-box; }
  body { font-family: sans-serif; margin: 0; }
  header { display: flex; align-items: center; justify-content: space-between; padding: 8px; border-bottom: 1px solid #ccc; }
  .site-name { font-weight: bold; }
  .nav-toggle { outline: none; border: 1px solid #999; background: #fff; padding: 4px 10px; }
  ul.nav-links { list-style: none; margin: 0; padding: 0 8px; position: absolute; opacity: 0; height: 0; overflow: hidden; }
  ul.nav-links.open { opacity: 1; height: auto; position: static; overflow: visible; }
  @media (min-width: 720px) {
    .nav-toggle { display: none; }
    ul.nav-links { opacity: 1; height: auto; position: static; overflow: visible; display: flex; gap: 16px; }
  }
</style>
</head>
<body>
<header>
  <span class="site-name">Example</span>
  <nav>
    <button type="button" class="nav-toggle" onclick="this.nextElementSibling.classList.toggle('open')">Menu</button>
    <ul class="nav-links">
      <li><a href="#products">Products</a></li>
      <li><a href="#pricing">Pricing</a></li>
      <li><a href="#docs">Docs</a></li>
    </ul>
  </nav>
</header>
<main id="main"><a id="after-nav" href="#main-content">First link after nav</a><p>Body content.</p></main>
</body>
</html>
```

The naive version never exposes the panel state, removes the focus ring with `outline: none`, and "hides" the collapsed links with `opacity: 0` while they remain keyboard-focusable.

## Corrected disclosure page (passes)

Extract to `.tmp/nav-disclosure.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Disclosure nav</title>
<style>
  * { box-sizing: border-box; }
  body { font-family: sans-serif; margin: 0; }
  header { display: flex; align-items: center; justify-content: space-between; padding: 8px; border-bottom: 1px solid #ccc; }
  .site-name { font-weight: bold; }
  .nav-toggle { border: 1px solid #999; background: #fff; padding: 4px 10px; }
  .nav-toggle:focus-visible, .nav-links a:focus-visible { outline-offset: 2px; }
  ul.nav-links { list-style: none; margin: 0; padding: 8px; display: none; }
  ul.nav-links li { margin: 4px 0; }
  nav:not([data-open="true"]) .nav-links { display: none; }
  nav[data-open="true"] .nav-links { display: block; }
  @media (min-width: 720px) {
    nav .nav-links, nav[data-open="false"] .nav-links, nav[data-open="true"] .nav-links { display: flex; gap: 16px; padding: 0 8px; }
  }
</style>
</head>
<body>
<header>
  <span class="site-name">Example</span>
  <nav id="site-nav" data-open="false">
    <button type="button" class="nav-toggle" aria-expanded="false" aria-controls="site-nav-links">Menu</button>
    <ul class="nav-links" id="site-nav-links">
      <li><a href="#products">Products</a></li>
      <li><a href="#pricing">Pricing</a></li>
      <li><a href="#docs">Docs</a></li>
    </ul>
  </nav>
</header>
<main id="main"><a id="after-nav" href="#main-content">First link after nav</a><p>Body content.</p></main>
<script>
  const nav = document.getElementById('site-nav');
  const button = nav.querySelector('.nav-toggle');
  const desktop = window.matchMedia('(min-width: 720px)');

  function syncBreakpoint() {
    if (desktop.matches && document.activeElement === button) {
      nav.querySelector('.nav-links a').focus();
    }
    button.hidden = desktop.matches;
  }
  desktop.addEventListener('change', syncBreakpoint);
  syncBreakpoint();

  button.addEventListener('click', () => {
    const open = nav.getAttribute('data-open') !== 'true';
    nav.setAttribute('data-open', String(open));
    button.setAttribute('aria-expanded', String(open));
  });
</script>
</body>
</html>
```

Key properties under test: `display: none` removes collapsed links from the tab order; one attribute (`data-open`) drives CSS and one handler syncs `aria-expanded`; the desktop media query shows the links regardless of stored state; the browser's `:focus-visible` ring is kept, with only `outline-offset` added.

The breakpoint handler moves focus from the toggle to the first desktop link before hiding the toggle. The verifier accepts focus on any visible matching link in the panel named by the button's `aria-controls`.

## Verification script

Extract to `.tmp/verify_nav.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_nav.js .tmp/nav-disclosure.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

The verifier requires a browser that supports `Element.checkVisibility()` with `opacityProperty: true` and `visibilityProperty: true`. An alternative visibility check must use the same criteria for the focused link in the controlled panel. The link must be rendered with a nonzero layout box, be visible according to CSS `visibility`, and have nonzero opacity on both the link and its ancestors.

```javascript
const { chromium } = require('playwright');

async function check(page, viewport, fn) {
  await page.setViewportSize(viewport);
  return fn(page);
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_nav.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage({ viewport: { width: 375, height: 800 } });
  await page.goto('file://' + require('path').resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Mobile width: initial collapsed state
  await check(page, { width: 375, height: 800 }, async (p) => {
    const button = p.locator('.nav-toggle');
    const expanded = await button.getAttribute('aria-expanded');
    expect('375px: toggle exposes aria-expanded="false" initially', expanded, expanded === 'false');
    const box = await button.boundingBox();
    expect('375px: toggle is visible', box !== null, box !== null);
    const linkBox = await p.locator('.nav-links a').first().boundingBox();
    expect('375px: collapsed panel is not displayed', linkBox === null, linkBox === null);
  });

  // Mouse toggle changes state and panel geometry
  await check(page, { width: 375, height: 800 }, async (p) => {
    const button = p.locator('.nav-toggle');
    await button.click();
    const expanded = await button.getAttribute('aria-expanded');
    const linkBox = await p.locator('.nav-links a').first().boundingBox();
    expect('375px: click opens panel and sets aria-expanded="true"', [expanded, linkBox !== null],
      expanded === 'true' && linkBox !== null);
    await button.click();
    const collapsed = await button.getAttribute('aria-expanded');
    const closedBox = await p.locator('.nav-links a').first().boundingBox();
    expect('375px: second click closes panel and sets aria-expanded="false"', [collapsed, closedBox === null],
      collapsed === 'false' && closedBox === null);
  });

  // Keyboard operation: Enter and Space toggle, focus ring visible
  await check(page, { width: 375, height: 800 }, async (p) => {
    const button = p.locator('.nav-toggle');
    await button.focus();
    await p.keyboard.press('Enter');
    let expanded = await button.getAttribute('aria-expanded');
    expect('375px: Enter opens panel (aria-expanded="true")', expanded, expanded === 'true');
    const outlineStyle = await button.evaluate((el) => getComputedStyle(el).outlineStyle);
    expect('375px: keyboard focus keeps a visible outline (not none)', outlineStyle, outlineStyle !== 'none');
    await p.keyboard.press('Enter');
    expanded = await button.getAttribute('aria-expanded');
    expect('375px: Enter closes panel (aria-expanded="false")', expanded, expanded === 'false');
    await p.keyboard.press('Space');
    expanded = await button.getAttribute('aria-expanded');
    expect('375px: Space opens panel (aria-expanded="true")', expanded, expanded === 'true');
  });

  // Tab from collapsed toggle must skip the hidden links
  await check(page, { width: 375, height: 800 }, async (p) => {
    // The previous block left the panel open; close it once to test collapsed tab order.
    await p.locator('.nav-toggle').click();
    await p.locator('.nav-toggle').focus();
    await p.keyboard.press('Tab');
    const afterNavFocused = await p.locator('#after-nav').evaluate((link) => document.activeElement === link);
    expect('375px: Tab from collapsed toggle reaches the link after nav', afterNavFocused, afterNavFocused);
  });

  // Widen with focus on the mobile toggle.
  const button = page.locator('.nav-toggle');
  await button.focus();
  const toggleFocused = await button.evaluate((el) => document.activeElement === el);
  expect('375px: toggle has focus before widening', toggleFocused, toggleFocused);
  await check(page, { width: 1280, height: 800 }, async (p) => {
    await button.waitFor({ state: 'hidden' });
    const buttonBox = await button.boundingBox();
    expect('1280px: toggle is not displayed', buttonBox, buttonBox === null);
    const panelId = await button.getAttribute('aria-controls');
    const { hasVisibleLink, transferred } = await p.locator('.nav-links a').evaluateAll((links, id) => {
      const panel = id ? document.getElementById(id) : null;
      const visibleLinks = links.filter((link) => {
        if (!panel?.contains(link)) return false;
        const { width, height } = link.getBoundingClientRect();
        return width > 0 && height > 0 && link.checkVisibility({
          opacityProperty: true,
          visibilityProperty: true,
        });
      });
      return {
        hasVisibleLink: visibleLinks.length > 0,
        transferred: visibleLinks.includes(document.activeElement),
      };
    }, panelId);
    expect('1280px: a controlled nav link is visible while stored state is collapsed', hasVisibleLink, hasVisibleLink);
    expect('1280px: focus moves from the toggle to a visible controlled nav link', transferred, transferred);
  });

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_nav.js .tmp/nav-broken.html   # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_nav.js .tmp/nav-disclosure.html  # corrected: expect exit 0
```

The baseline must report failures for at least the `aria-expanded`, focus-ring, and tab-order assertions; the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

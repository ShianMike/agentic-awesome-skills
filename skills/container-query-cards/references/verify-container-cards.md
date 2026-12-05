# Verify container-query cards in a wide column and a narrow sidebar

This reference contains a corrected fixture page, a viewport-media-query baseline, and a Playwright script that measures the same card component in two placements at one viewport width. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/container-cards.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Container query cards</title>
<style>
  body { font-family: sans-serif; margin: 0; }
  .layout { display: grid; grid-template-columns: 1fr 300px; gap: 24px; padding: 16px; }
  .media-card { container-type: inline-size; border: 1px solid #ccc; border-radius: 8px; padding: 12px; }
  .media-card .body { display: grid; gap: 12px; }
  .thumb { width: 100%; height: 120px; background: #345; border-radius: 6px; }
  .title { font-weight: bold; margin: 0 0 4px; }
  .text { margin: 0; }
  @container (min-width: 400px) {
    .media-card .body { grid-template-columns: 160px 1fr; align-items: start; }
    .thumb { height: 120px; }
  }
</style>
</head>
<body>
<div class="layout">
  <main id="main-col">
    <article class="media-card" id="main-card">
      <div class="body">
        <div class="thumb"></div>
        <div>
          <h2 class="title">Release notes</h2>
          <p class="text">Version 3.2 ships the new import flow and fixes 14 issues.</p>
        </div>
      </div>
    </article>
  </main>
  <aside id="sidebar-col">
    <article class="media-card" id="sidebar-card">
      <div class="body">
        <div class="thumb"></div>
        <div>
          <h2 class="title">Release notes</h2>
          <p class="text">Version 3.2 ships the new import flow and fixes 14 issues.</p>
        </div>
      </div>
    </article>
  </aside>
</div>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/container-cards-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Viewport media query cards</title>
<style>
  body { font-family: sans-serif; margin: 0; }
  .layout { display: grid; grid-template-columns: 1fr 300px; gap: 24px; padding: 16px; }
  .media-card { border: 1px solid #ccc; border-radius: 8px; padding: 12px; }
  .media-card .body { display: grid; gap: 12px; }
  .thumb { width: 100%; height: 120px; background: #345; border-radius: 6px; }
  .title { font-weight: bold; margin: 0 0 4px; }
  .text { margin: 0; }
  @media (min-width: 720px) {
    .media-card .body { grid-template-columns: 160px 1fr; align-items: start; }
  }
</style>
</head>
<body>
<div class="layout">
  <main id="main-col">
    <article class="media-card" id="main-card">
      <div class="body">
        <div class="thumb"></div>
        <div>
          <h2 class="title">Release notes</h2>
          <p class="text">Version 3.2 ships the new import flow and fixes 14 issues.</p>
        </div>
      </div>
    </article>
  </main>
  <aside id="sidebar-col">
    <article class="media-card" id="sidebar-card">
      <div class="body">
        <div class="thumb"></div>
        <div>
          <h2 class="title">Release notes</h2>
          <p class="text">Version 3.2 ships the new import flow and fixes 14 issues.</p>
        </div>
      </div>
    </article>
  </aside>
</div>
</body>
</html>
```

At a 1280px viewport the media query turns both cards horizontal, so the sidebar card gets a cramped text column. The component never responds to its own 300px container.

## Verification script

Extract to `.tmp/verify_container_cards.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_container_cards.js .tmp/container-cards.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

function measure(page, id) {
  return page.evaluate((regionId) => {
    const region = document.getElementById(regionId);
    const card = region.querySelector('.media-card');
    const bounds = region.getBoundingClientRect();
    const thumb = card.querySelector('.thumb').getBoundingClientRect();
    const text = card.querySelector('.title').getBoundingClientRect();
    const crossesRegion = [card, ...card.querySelectorAll('*')].some((element) => {
      const { left, right } = element.getBoundingClientRect();
      return left < bounds.left - 1 || right > bounds.right + 1;
    });
    return {
      cardWidth: card.getBoundingClientRect().width,
      horizontal: thumb.right <= text.left + 1 && text.top < thumb.bottom,
      stacked: Math.abs(text.left - thumb.left) < 2 && text.top >= thumb.bottom - 1,
      overflow: crossesRegion || region.scrollWidth > region.clientWidth + 1,
    };
  }, id);
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_container_cards.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.setViewportSize({ width: 1280, height: 800 });
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  const mainCard = await measure(page, 'main-col');
  const sidebarCard = await measure(page, 'sidebar-col');
  const overflow = await page.evaluate(() => document.documentElement.scrollWidth > window.innerWidth + 1);

  expect(`main card is wide (${Math.round(mainCard.cardWidth)}px)`, mainCard.cardWidth, mainCard.cardWidth > 400);
  expect('main card lays out horizontally at the same viewport', mainCard,
    mainCard.horizontal === true && mainCard.stacked === false);
  expect(`sidebar card is narrow (${Math.round(sidebarCard.cardWidth)}px)`, sidebarCard.cardWidth,
    sidebarCard.cardWidth < 400);
  expect('sidebar card with the same markup stacks inside its own container', sidebarCard,
    sidebarCard.stacked === true && sidebarCard.horizontal === false);
  expect('no horizontal overflow from the main column', mainCard.overflow, !mainCard.overflow);
  expect('no horizontal overflow from the sidebar', sidebarCard.overflow, !sidebarCard.overflow);
  expect('no horizontal overflow on the page', overflow, overflow === false);

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_container_cards.js .tmp/container-cards-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_container_cards.js .tmp/container-cards.html          # corrected: expect exit 0
```

The baseline must fail the sidebar assertion (the card goes horizontal in the narrow column); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

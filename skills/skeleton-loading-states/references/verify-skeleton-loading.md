# Verify a skeleton loading state without layout shift

This reference contains a corrected skeleton fixture, a naive spinner baseline, and a Playwright script that measures container geometry across the loading swap. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

## Corrected fixture page (passes)

Extract to `.tmp/skeleton-card.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Skeleton loading card</title>
<style>
  body { font-family: sans-serif; margin: 16px; }
  .card { border: 1px solid #ccc; border-radius: 8px; padding: 16px; width: 320px; }
  .row { display: flex; gap: 12px; align-items: flex-start; }
  .avatar, .skeleton-avatar { width: 48px; height: 48px; border-radius: 50%; flex: none; }
  .avatar { background: #345; color: #fff; display: flex; align-items: center; justify-content: center; }
  .name, .skeleton-name { height: 22px; margin: 4px 0 6px; }
  .name { font-weight: bold; font-size: 17px; line-height: 22px; }
  .line, .skeleton-line { height: 16px; margin: 4px 0; }
  .skeleton-avatar, .skeleton-name, .skeleton-line { background: #e2e2e2; border-radius: 4px; }
  .skeleton-name { width: 140px; }
  .skeleton-line { width: 100%; }
  .skeleton-line.short { width: 70%; }
  .shimmer { animation: pulse 1.4s ease-in-out infinite; }
  @media (prefers-reduced-motion: reduce) {
    .shimmer { animation: none; }
  }
  @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.55; } }
  .visually-hidden { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
  button { font: inherit; margin-bottom: 12px; }
</style>
</head>
<body>
<button id="reload" type="button">Reload profile</button>
<div class="card" id="card" aria-busy="true">
  <div class="skeleton-body" id="skeleton-body">
    <div class="row">
      <div class="skeleton-avatar shimmer"></div>
      <div>
        <div class="skeleton-name shimmer"></div>
        <div class="skeleton-line shimmer"></div>
        <div class="skeleton-line short shimmer"></div>
      </div>
    </div>
  </div>
  <div class="content" id="content" hidden>
    <div class="row">
      <div class="avatar">AM</div>
      <div>
        <div class="name">Ada Marlowe</div>
        <div class="line">Product engineer.</div>
        <div class="line">Joined 2026.</div>
      </div>
    </div>
  </div>
  <p id="load-status" class="visually-hidden" role="status">Loading profile.</p>
</div>
<script>
  const card = document.getElementById('card');
  const skeleton = document.getElementById('skeleton-body');
  const content = document.getElementById('content');
  const status = document.getElementById('load-status');

  function showSkeleton() {
    content.hidden = true;
    skeleton.hidden = false;
    card.setAttribute('aria-busy', 'true');
    status.textContent = 'Loading profile.';
  }

  function showContent() {
    skeleton.hidden = true;
    content.hidden = false;
    card.removeAttribute('aria-busy');
    status.textContent = 'Profile loaded.';
  }

  showSkeleton();
  setTimeout(showContent, 400);

  document.getElementById('reload').addEventListener('click', () => {
    showSkeleton();
    setTimeout(showContent, 400);
  });
</script>
</body>
</html>
```

The skeleton mirrors the loaded geometry: same 48px circle, same 22px name height, same 16px line heights and margins, so the card's bounding box cannot change across the swap.

## Naive baseline page (fails)

Extract to `.tmp/skeleton-card-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Spinner card</title>
<style>
  body { font-family: sans-serif; margin: 16px; }
  .card { border: 1px solid #ccc; border-radius: 8px; padding: 16px; width: 320px; }
  .row { display: flex; gap: 12px; align-items: flex-start; }
  .avatar { width: 48px; height: 48px; border-radius: 50%; flex: none; background: #345; color: #fff; display: flex; align-items: center; justify-content: center; }
  .name { font-weight: bold; font-size: 17px; line-height: 22px; height: 22px; margin: 4px 0 6px; }
  .line { height: 16px; margin: 4px 0; }
  .spinner { color: #888; padding: 12px 0; }
  button { font: inherit; margin-bottom: 12px; }
</style>
</head>
<body>
<button id="reload" type="button">Reload profile</button>
<div class="card" id="card">
  <div class="spinner-body" id="skeleton-body"><p class="spinner">Loading…</p></div>
  <div class="content" id="content" hidden>
    <div class="row">
      <div class="avatar">AM</div>
      <div>
        <div class="name">Ada Marlowe</div>
        <div class="line">Product engineer.</div>
        <div class="line">Joined 2026.</div>
      </div>
    </div>
  </div>
</div>
<script>
  const skeleton = document.getElementById('skeleton-body');
  const content = document.getElementById('content');
  function showSkeleton() { content.hidden = true; skeleton.hidden = false; }
  function showContent() { skeleton.hidden = true; content.hidden = false; }
  showSkeleton();
  setTimeout(showContent, 400);
  document.getElementById('reload').addEventListener('click', () => {
    showSkeleton();
    setTimeout(showContent, 400);
  });
</script>
</body>
</html>
```

The spinner occupies far less height than the loaded content, has no `aria-busy` or status announcement, and every load visibly reflows the page.

## Verification script

Extract to `.tmp/verify_skeleton.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_skeleton.js .tmp/skeleton-card.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const path = require('path');

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_skeleton.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file://' + path.resolve(fixture));
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  // Loading state: skeleton visible, aria-busy set, status present
  const loading = await page.evaluate(() => ({
    skeletonVisible: !document.getElementById('skeleton-body').hidden,
    ariaBusy: document.getElementById('card').getAttribute('aria-busy'),
    statusText: document.getElementById('load-status') ? document.getElementById('load-status').textContent.trim() : '',
  }));
  const loadBox = await page.locator('#card').boundingBox();
  expect('loading: skeleton region is visible', loading.skeletonVisible, loading.skeletonVisible === true);
  expect('loading: container exposes aria-busy="true"', loading.ariaBusy, loading.ariaBusy === 'true');
  expect('loading: role="status" announces loading', loading.statusText, loading.statusText.length > 0);
  expect('loading: card has measurable geometry', loadBox, loadBox !== null && loadBox.height > 0);

  // Wait for the swap and compare geometry
  await page.waitForSelector('#content:not([hidden])', { timeout: 5000 });
  const loaded = await page.evaluate(() => ({
    skeletonHidden: document.getElementById('skeleton-body').hidden,
    contentVisible: !document.getElementById('content').hidden,
    ariaBusy: document.getElementById('card').getAttribute('aria-busy'),
    statusText: document.getElementById('load-status') ? document.getElementById('load-status').textContent.trim() : '',
  }));
  const loadedBox = await page.locator('#card').boundingBox();
  expect('loaded: skeleton removed and content shown', loaded,
    loaded.skeletonHidden === true && loaded.contentVisible === true);
  expect('loaded: aria-busy removed', loaded.ariaBusy, loaded.ariaBusy === null);
  expect('no layout shift across the swap: identical container box',
    [loadBox.height, loadBox.width, loadedBox.height, loadedBox.width],
    loadBox.height === loadedBox.height && loadBox.width === loadedBox.width);

  // Reload path: skeleton returns with aria-busy again
  await page.click('#reload');
  const reloadState = await page.evaluate(() => ({
    skeletonVisible: !document.getElementById('skeleton-body').hidden,
    ariaBusy: document.getElementById('card').getAttribute('aria-busy'),
  }));
  expect('reload: skeleton returns with aria-busy="true"', reloadState,
    reloadState.skeletonVisible === true && reloadState.ariaBusy === 'true');

  // Reduced motion: shimmer animation disabled
  await page.emulateMedia({ reducedMotion: 'reduce' });
  const anim = await page.evaluate(() => {
    const el = document.querySelector('.shimmer');
    return el ? getComputedStyle(el).animationName : 'no-skeleton';
  });
  expect('prefers-reduced-motion: shimmer animation is disabled', anim, anim === 'none');

  await browser.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_skeleton.js .tmp/skeleton-card-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_skeleton.js .tmp/skeleton-card.html         # corrected: expect exit 0
```

The baseline must fail at least the `aria-busy`, status, and layout-shift assertions; the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

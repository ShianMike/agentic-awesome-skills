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
  .skeleton-avatar, .skeleton-name, .skeleton-line { background: #e2e2e2; }
  .skeleton-name, .skeleton-line { border-radius: 4px; }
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
</div>
<p id="load-status" class="visually-hidden" role="status"></p>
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

  let swapTimer;
  function loadProfile() {
    clearTimeout(swapTimer);
    showSkeleton();
    swapTimer = setTimeout(showContent, 400);
  }

  // Give the initially empty status a rendering opportunity before writing to it.
  requestAnimationFrame(() => requestAnimationFrame(loadProfile));
  document.getElementById('reload').addEventListener('click', loadProfile);
</script>
</body>
</html>
```

The skeleton mirrors the loaded geometry with a 48px circle, a 22px name, and 16px lines with matching margins. The status is a sibling of the card so it can update while the card is busy.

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

The spinner occupies a different height from the loaded content and has no `aria-busy` or live status.

## Verification script

Extract to `.tmp/verify_skeleton.js` and run with local Playwright 1.45 or later for the clock API, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_skeleton.js .tmp/skeleton-card.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const { pathToFileURL } = require('node:url');

function cardState(page) {
  return page.evaluate(() => {
    const card = document.getElementById('card');
    const status = document.getElementById('load-status');
    const shimmer = document.querySelector('.shimmer');
    const { width, height } = card.getBoundingClientRect();
    return {
      skeletonVisible: document.getElementById('skeleton-body').getClientRects().length > 0,
      contentVisible: document.getElementById('content').getClientRects().length > 0,
      ariaBusy: card.getAttribute('aria-busy'),
      statusRole: status?.getAttribute('role') ?? null,
      statusText: status?.textContent.trim() ?? null,
      statusOutsideBusy: Boolean(status && !card.contains(status) && !status.closest('[aria-busy="true"]')),
      box: { width, height },
      shimmerAnimation: shimmer ? getComputedStyle(shimmer).animationName : null,
    };
  });
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_skeleton.js <fixture.html>');
  const browser = await chromium.launch();
  const page = await browser.newPage();
  // Hold the fixture's timers before navigation so loading cannot end mid-measurement.
  await page.clock.install({ time: new Date('2026-01-01T00:00:00Z') });
  await page.clock.pauseAt(new Date('2026-01-01T00:00:10Z'));
  await page.goto(pathToFileURL(fixture).href);
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}${ok ? '' : ' ' + JSON.stringify(actual)}`);
    if (!ok) failures.push(name);
  };

  const statusMatches = (state, message) =>
    state.statusRole === 'status' && state.statusText === message && state.statusOutsideBusy;
  const initial = await cardState(page);
  expect('initial: an empty status is already mounted outside the busy region', initial, statusMatches(initial, ''));

  // Run the loading announcement's animation frames and capture the box before the 400 ms swap.
  await page.clock.runFor(50);
  const loading = await cardState(page);
  expect('loading: skeleton is visible and content is hidden', loading, loading.skeletonVisible && !loading.contentVisible);
  expect('loading: container exposes aria-busy="true"', loading.ariaBusy, loading.ariaBusy === 'true');
  expect('loading: an external status reads "Loading profile."', loading, statusMatches(loading, 'Loading profile.'));
  expect('loading: card has measurable geometry', loading.box, loading.box.width > 0 && loading.box.height > 0);

  await page.clock.runFor(400);
  const loaded = await cardState(page);
  expect('loaded: skeleton is hidden and content is visible', loaded, !loaded.skeletonVisible && loaded.contentVisible);
  expect('loaded: aria-busy removed', loaded.ariaBusy, loaded.ariaBusy === null);
  expect('loaded: status reads "Profile loaded."', loaded, statusMatches(loaded, 'Profile loaded.'));
  expect(`loading (${loading.box.width}×${loading.box.height}) and loaded (${loaded.box.width}×${loaded.box.height}) card dimensions match`,
    [loading.box, loaded.box],
    loading.box.height === loaded.box.height && loading.box.width === loaded.box.width);

  await page.locator('#reload').focus();
  await page.keyboard.press('Enter');
  const reload = await cardState(page);
  expect('reload: skeleton returns with aria-busy="true"', reload,
    reload.skeletonVisible && !reload.contentVisible && reload.ariaBusy === 'true');
  expect('reload: an external status reads "Loading profile."', reload, statusMatches(reload, 'Loading profile.'));

  // Reduced motion: shimmer animation disabled
  await page.emulateMedia({ reducedMotion: 'reduce' });
  const reduced = await cardState(page);
  expect('prefers-reduced-motion: shimmer animation is disabled', [reload.shimmerAnimation, reduced.shimmerAnimation],
    reload.shimmerAnimation === 'pulse' && reduced.shimmerAnimation === 'none');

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

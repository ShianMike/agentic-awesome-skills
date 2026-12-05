# Verify video caption tracks in a real browser

This reference contains a corrected fixture page, a captionless baseline, a WebVTT file, and a Playwright script that serves everything from a loopback-only HTTP server (browsers block caption resources on `file:` origins) and measures the track's wiring. Extract each fenced block, run the script twice, and require the baseline to fail and the corrected fixture to pass.

Extract the blocks with these targets:

- `html` block 0 → `.tmp/captions.html`
- `html` block 1 → `.tmp/captions-broken.html`
- `text` block 0 → `.tmp/captions.en.vtt`
- `javascript` block 0 → `.tmp/verify_captions.js`

All four files must sit in the same directory (the worktree's `.tmp/`).

## Corrected fixture page (passes)

Extract to `.tmp/captions.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Video with captions</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  #cc-toggle { font: inherit; padding: 6px 12px; margin-top: 8px; }
</style>
</head>
<body>
<video id="clip" controls width="320" height="180" muted playsinline>
  <track id="en" src="captions.en.vtt" kind="captions" srclang="en" label="English" default>
</video>
<p>
  <button type="button" id="cc-toggle" aria-pressed="true">Captions: on</button>
</p>
<script>
  const video = document.getElementById('clip');
  const toggle = document.getElementById('cc-toggle');
  toggle.addEventListener('click', () => {
    const track = video.textTracks[0];
    const show = track.mode !== 'showing';
    track.mode = show ? 'showing' : 'hidden';
    toggle.setAttribute('aria-pressed', String(show));
    toggle.textContent = show ? 'Captions: on' : 'Captions: off';
  });
</script>
</body>
</html>
```

## Naive baseline page (fails)

Extract to `.tmp/captions-broken.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Video without captions</title>
<style>
  body { font-family: sans-serif; margin: 24px; }
  #cc-toggle { font: inherit; padding: 6px 12px; margin-top: 8px; }
</style>
</head>
<body>
<video id="clip" controls width="320" height="180" muted playsinline>
</video>
<p>
  <button type="button" id="cc-toggle" aria-pressed="true">Captions: on</button>
</p>
<script>
  document.getElementById('cc-toggle').addEventListener('click', () => {});
</script>
</body>
</html>
```

The baseline ships no track: the toggle is a no-op, and assistive tech has no caption data at all.

## Captions file

Extract to `.tmp/captions.en.vtt`:

```text
WEBVTT

00:00.000 --> 00:02.000
Welcome to the release walkthrough.

00:02.000 --> 00:04.000
Today we ship the import flow.
```

## Verification script

Extract to `.tmp/verify_captions.js` and run with a locally installed Playwright, e.g. `NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_captions.js .tmp/captions.html`. On hosts where the browser needs extra shared libraries or fonts, set `LD_LIBRARY_PATH` and `FONTCONFIG_FILE` for the run.

```javascript
const { chromium } = require('playwright');
const http = require('http');
const fs = require('fs');
const path = require('path');

function serve(dir) {
  const types = { '.html': 'text/html', '.vtt': 'text/vtt' };
  const server = http.createServer((req, res) => {
    const file = path.join(dir, path.normalize(req.url).replace(/^(\.\.[/\\])+/, ''));
    fs.readFile(file, (err, data) => {
      if (err) { res.writeHead(404); res.end(); return; }
      res.writeHead(200, { 'Content-Type': types[path.extname(file)] || 'application/octet-stream' });
      res.end(data);
    });
  });
  return new Promise((resolve) => server.listen(0, '127.0.0.1', () =>
    resolve({ server, url: `http://127.0.0.1:${server.address().port}` })));
}

async function main() {
  const fixture = process.argv[2];
  if (!fixture) throw new Error('usage: node verify_captions.js <fixture.html>');
  const dir = path.dirname(path.resolve(fixture));
  const { server, url } = await serve(dir);
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto(url + '/' + path.basename(fixture));
  await page.waitForTimeout(600);
  const failures = [];
  const expect = (name, actual, ok) => {
    console.log(`${ok ? 'PASS' : 'FAIL'} ${name}`);
    if (!ok) failures.push(name);
  };

  const state = await page.evaluate(() => {
    const video = document.getElementById('clip');
    const track = video.textTracks[0];
    return {
      trackCount: video.textTracks.length,
      kind: track ? track.kind : '',
      language: track ? track.language : '',
      label: track ? track.label : '',
      mode: track ? track.mode : '',
      cueCount: track && track.cues ? track.cues.length : -1,
    };
  });

  expect('video exposes exactly one text track', state.trackCount, state.trackCount === 1);
  expect('track kind is "captions"', state.kind, state.kind === 'captions');
  expect('track declares srclang="en"', state.language, state.language === 'en');
  expect('track has a human label ("English")', state.label, state.label === 'English');
  expect('default attribute makes captions show initially (mode "showing")', state.mode,
    state.mode === 'showing');
  expect('caption cues actually loaded over HTTP', state.cueCount, state.cueCount >= 2);

  // Toggle: hide then show again
  await page.click('#cc-toggle');
  const hidden = await page.evaluate(() => {
    const track = document.getElementById('clip').textTracks[0];
    return {
      mode: track ? track.mode : 'no-track',
      pressed: document.getElementById('cc-toggle').getAttribute('aria-pressed'),
    };
  });
  expect('toggle turns captions off (mode "hidden")', hidden.mode, hidden.mode === 'hidden');
  expect('toggle exposes aria-pressed="false"', hidden.pressed, hidden.pressed === 'false');
  await page.click('#cc-toggle');
  const shown = await page.evaluate(() => {
    const track = document.getElementById('clip').textTracks[0];
    return track ? track.mode : 'no-track';
  });
  expect('toggle turns captions back on', shown, shown === 'showing');

  await browser.close();
  server.close();
  console.log(failures.length === 0 ? 'ALL CHECKS PASSED' : `${failures.length} CHECK(S) FAILED`);
  process.exit(failures.length === 0 ? 0 : 1);
}

main().catch((e) => { console.error('ERROR', e.message); process.exit(1); });
```

## Recorded runs

Run both fixtures and capture exit codes and output:

```bash
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_captions.js .tmp/captions-broken.html  # baseline: expect exit 1
NODE_PATH=/path/to/playwright/node_modules node .tmp/verify_captions.js .tmp/captions.html         # corrected: expect exit 0
```

The baseline must fail the track, mode, and cue assertions (it has no track at all); the corrected page must pass every check. If a browser run is impossible in the environment, keep the fixture for the next maintainer and state explicitly that only source review and structural validation were done.

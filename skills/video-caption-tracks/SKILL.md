---
name: video-caption-tracks
description: "Add captions to HTML video with track elements, kind/srclang/label metadata, default-on captions, and a working toggle. Use when silent or muted videos ship without captions."
category: design
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [video, captions, accessibility, media, frontend]
---

# Video caption tracks

## Overview

Muted autoplaying videos are everywhere, and most ship without captions — deaf users and noisy-environment users get decorative motion. This skill attaches real WebVTT caption tracks to `<video>` with correct metadata (`kind="captions"`, `srclang`, a human `label`), turns captions on by default where appropriate with the `default` attribute, and provides a visible toggle that flips the track's mode with its state exposed. A runnable fixture serves the video over a loopback HTTP server (caption cues are blocked on `file:` origins), and measures the track's presence, metadata, default-on mode, loaded cues, and toggle behavior — against a captionless baseline.

## When to Use

- Any video with speech or meaningful audio needs captions; muted background videos need them whenever text in the video matters.
- An audit reports videos with no captions or tracks with missing `srclang`/`label` (which browsers list as "Unknown").
- Use this skill for the caption track itself. Autoplay and pause behavior belongs to `better-accessibility` (motion rules); audio description and transcripts are separate deliverables; player frameworks handle captions via their own config.

## Prerequisites

- The video element and a WebVTT file with correctly timed cues for its audio.
- A browser automation runner such as Playwright; the fixture uses a loopback-only HTTP server because browsers block caption resources on `file:` origins. No external network, accounts, or services.

## How It Works

### 1. Establish the inputs

Produce or obtain the WebVTT for the video's audio. Record the language (`srclang`) and a human label ("English", not the locale code). Decide whether captions default on (muted autoplay or deaf-first contexts: yes; user-initiated sound playback: preference).

### 2. Implement the caption track

- Attach `<track kind="captions" srclang="en" label="English" src="captions.en.vtt" default>` inside the `<video>`. `kind="captions"` is for the audio's transcription; `subtitles` is for translation — pick correctly.
- Every track needs a real `label`: browsers show a bare "Unknown" entry otherwise, and users cannot pick a language they cannot name.
- Add a visible captions toggle (native controls offer one, but custom chrome often hides it): it flips `video.textTracks[0].mode` between `"showing"` and `"hidden"`, exposes its state with `aria-pressed`, and never needs focus trapped.
- The VTT must be served with the video (same-origin or CORS-clean); local `file://` development blocks caption loading entirely — test over HTTP.

### 3. Verify the result

Run the reference fixture's Playwright script. It serves the fixture on a loopback HTTP server and measures: exactly one captions track with correct `kind`, `language`, and `label`; `default` makes its mode `"showing"` with cues actually loaded; the toggle flips the mode both ways with `aria-pressed` tracking; and the baseline (no track) exposes zero tracks. Report any path not exercised.

## Examples

```text
User request: "Our landing-page video autoplays muted with a voiceover and nobody can tell what it says."
Inputs: hero video, captions.en.vtt with the voiceover; Playwright 1.x with a local Chromium.
Expected result: one English captions track, showing by default with cues loaded, and a working toggle; all fixture assertions pass.
```

The runnable fixture, the captionless baseline, and the exact commands are in [verify-captions.md](references/verify-captions.md).

## Limitations

- Covers one caption track and its toggle. Multiple languages, subtitle translation tracks, audio description, chapter tracks, and the native browser captions menu are not exercised.
- The fixture uses a video element without a playable source (track semantics load regardless); actual caption rendering overlaid on decoded video is not visually verified, and headless codec support varies.
- The fixture measures `textTracks` state and cue counts — not real screen-reader or visual caption styling.
- Passing the fixture does not certify the captions' accuracy or timing; only the track wiring is established.

## Safety and side effects

The workflow edits project frontend code (state change: `risk: critical`) only when implementation is requested; review-only use is read-only. Verification serves a synthetic fixture from an ephemeral loopback-only HTTP server inside the test script; no external network, accounts, or data leave the machine, and no deployments. Do not commit generated `.tmp/` outputs.

## Sources and related skills

- MDN: [`<track>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/track), [`TextTrack`](https://developer.mozilla.org/en-US/docs/Web/API/TextTrack), [WebVTT](https://developer.mozilla.org/en-US/docs/Web/API/WebVTT_API)
- WCAG 2.2: [1.2.2 Captions (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html)
- Related skills: `better-accessibility`, `skeleton-loading-states` (pending), `responsive-embeds` (pending)

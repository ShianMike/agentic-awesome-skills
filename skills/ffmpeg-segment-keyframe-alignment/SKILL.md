---
name: ffmpeg-segment-keyframe-alignment
description: Fix FFmpeg video segments that miss target cut times. Align encoder keyframes with segment requests and verify independently decoded frames.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [ffmpeg, video, keyframes, segmentation, media-pipelines]
---

# FFmpeg segment keyframe alignment

Align video keyframes with the split times requested from the FFmpeg segment muxer. When the reference stream has no usable keyframe at a requested time, the next eligible keyframe can move the cut.

## When to Use

- `-segment_time` produces files with unexpected durations or too few segments.
- Packet-copy segmentation misses the requested split points in an existing encoded input.
- Every segment must decode on its own and the expected output duration is specified in frames or timestamps.

## Prerequisites

- The encoding and muxing commands, source timing, target cut times and intended reference stream.
- The output format and expected duration policy, including the final partial segment.
- FFmpeg with the segment muxer and `libx264`. The worked example uses Python 3.11 and a Windows FFmpeg build.

## 1. Inspect the actual video timing

1. Identify the muxer and the reference stream before changing options. For the segment muxer, set `-reference_stream` when automatic selection would be ambiguous.
2. Inspect keyframe presentation timestamps in the encoded input. When FFprobe is available, request video frames as JSON and compare `key_frame` and `best_effort_timestamp_time` with expected cut times.
3. Identify the output encoder time base and whether the input is constant frame rate. Convert requested times to attainable frame timestamps before claiming a particular boundary is exact.

## 2. Arrange keyframes at the intended splits

- If encoding is possible, use an encoder-supported keyframe schedule such as `-force_key_frames`. Confirm the forced frames are suitable entry points and keep groups of pictures closed when segments must stand alone.
- For existing compressed input and stream copy, use attainable keyframe boundaries or re-encode when precise cuts are required.
- Use `-segment_time_delta` only for a defined timestamp-rounding tolerance. For constant frame rate, FFmpeg documents half a frame interval as a starting bound for rounding error.
- Keep the selected format and stream mapping. Test independently decoded segments before enabling cuts away from keyframes.

## 3. Verify the delivered media

- Compare the segment file count and each segment's decoded frame count or observed timestamps with the intended boundaries.
- Decode each segment on its own and check continuity and order across concatenated frames. For a lossless test sequence, compare decoded bytes with the source.
- In production, compare actual presentation timing and player behavior when audio, a playlist, variable frame rates or multiple renditions are part of the contract.

## Example

[Split a constant-rate video into verified segments](references/verify-one-second-segments.md) produces a synthetic lossless video and compares two keyframe schedules against the same muxer settings.

## Limitations

- The fixture checks one constant-rate video track in Matroska segments and exactly one-second cuts. Audio synchronization, playlists, rendition alignment and final partial segments need independent tests.
- Forced keyframes can affect compression. Measure the bitrate, encoder cost and playback behavior for the actual delivery profile.

## Safety and Side Effects

The fixture creates synthetic video segments in a fresh local directory. Apply the workflow to a copy of real input and check the output pattern before encoding over any existing media.

## Related Skills and Documentation

- [Video content extractor](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/video-content-extractor/SKILL.md) for frame extraction and OCR from media files.
- [FFmpeg segment muxer](https://ffmpeg.org/ffmpeg-formats.html#segment_002c-stream_005fsegment_002c-ssegment) for reference streams, boundary rounding and duration controls.
- [FFmpeg video options](https://ffmpeg.org/ffmpeg-doc.html#Advanced-Video-options) for encoder keyframe placement.

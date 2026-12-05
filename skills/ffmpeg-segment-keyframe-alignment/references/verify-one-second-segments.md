# Split a constant-rate video into verified segments

Use Python 3.11 in a disposable environment with `imageio-ffmpeg==0.8.1`. On Windows x64 the wheel includes a native FFmpeg executable. Save as `verify_segments.py` in a writable scratch directory.

```python
import argparse
import json
import subprocess
import tempfile
from pathlib import Path

from imageio_ffmpeg import get_ffmpeg_exe

parser = argparse.ArgumentParser()
parser.add_argument("mode", choices=("sparse", "aligned"))
mode = parser.parse_args().mode

ffmpeg = get_ffmpeg_exe()
rate = 12
width = height = 32
seconds = 4
bytes_per_frame = width * height * 3 // 2
source = f"testsrc2=size={width}x{height}:rate={rate}:duration={seconds}"
source_args = ("-f", "lavfi", "-i", source)
scratch = Path(tempfile.mkdtemp(prefix="ffmpeg-segments-", dir=".")).resolve()


def run(*args):
    return subprocess.run(
        [ffmpeg, "-hide_banner", "-loglevel", "error", "-nostdin", *args],
        check=True, stdout=subprocess.PIPE,
    ).stdout


def decode(*input_args):
    return run(
        *input_args, "-map", "0:v:0", "-pix_fmt", "yuv420p",
        "-threads:v", "1", "-fps_mode", "passthrough", "-f", "rawvideo", "-",
    )


forced = ("-force_key_frames", "expr:gte(t,n_forced)") if mode == "aligned" else ()
run(
    *source_args, "-map", "0:v:0", "-c:v", "libx264", "-crf", "0",
    "-g", str(2 * rate), "-sc_threshold", "0", "-bf", "0", *forced,
    "-f", "segment", "-segment_time", "1", "-reset_timestamps", "1",
    str(scratch / "part-%03d.mkv"),
)

pieces = [decode("-i", str(path)) for path in sorted(scratch.glob("part-*.mkv"))]
expected = decode(*source_args)
assert len(expected) == rate * seconds * bytes_per_frame
assert all(len(piece) % bytes_per_frame == 0 for piece in pieces)
counts = [len(piece) // bytes_per_frame for piece in pieces]
same_frames = b"".join(pieces) == expected
print(json.dumps({"mode": mode, "frames_per_segment": counts, "same_frames": same_frames}))
assert same_frames, "Decoded frames were lost, changed or reordered"
assert counts == [rate] * seconds, "Segments missed the one-second boundaries"
```

```powershell
python verify_segments.py sparse
python verify_segments.py aligned
```

- `sparse` exits 1. The two-second keyframe interval produces two independently decodable segments of 24 frames each.
- `aligned` exits 0. Forcing keyframes at each whole second produces four independently decodable segments of 12 frames each.
- Both modes preserve all decoded frames byte for byte. The assertion distinguishes incorrect boundaries from altered video content.

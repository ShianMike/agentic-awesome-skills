# Select the intended crop at every breakpoint

Use Python 3.11, `playwright==1.65.2` and installed Chrome. Save as `verify_picture_sources.py`. Three solid-color PNGs stand in for crops of the same subject. The test uses the file names, intrinsic dimensions and rendered ratios to identify each choice.

```python
import argparse
import json
import struct
import tempfile
import zlib
from pathlib import Path

from playwright.sync_api import sync_playwright

parser = argparse.ArgumentParser()
parser.add_argument("mode", choices=("broad-first", "specific-first"))
mode = parser.parse_args().mode
scratch = Path(tempfile.mkdtemp(prefix="picture-sources-", dir=".")).resolve()
crops = {
    "phone": (48, 72, (55, 83, 135)),
    "tablet": (80, 60, (115, 76, 47)),
    "wide": (96, 48, (46, 103, 84)),
}


def chunk(name, data):
    return struct.pack("!I", len(data)) + name + data + struct.pack("!I", zlib.crc32(name + data))


for crop, (width, height, color) in crops.items():
    scanlines = (b"\x00" + bytes(color) * width) * height
    image = b"\x89PNG\r\n\x1a\n"
    image += chunk(b"IHDR", struct.pack("!IIBBBBB", width, height, 8, 2, 0, 0, 0))
    image += chunk(b"IDAT", zlib.compress(scanlines))
    image += chunk(b"IEND", b"")
    (scratch / f"{crop}.png").write_bytes(image)

phone = '<source media="(max-width: 640px)" srcset="phone.png" width="48" height="72">'
tablet = '<source media="(max-width: 1024px)" srcset="tablet.png" width="80" height="60">'
sources = (tablet, phone) if mode == "broad-first" else (phone, tablet)
html = (
    '<meta charset="utf-8"><style>img { display: block; width: min(100%, 240px); height: auto; }</style>'
    + "<picture>" + "".join(sources)
    + '<img src="wide.png" width="96" height="48" alt="Illustrative warehouse view"></picture>'
)
page_file = scratch / "index.html"
page_file.write_text(html, encoding="utf-8")

expected = {390: "phone", 640: "phone", 641: "tablet", 1024: "tablet", 1025: "wide"}
results = {}
with sync_playwright() as playwright:
    browser = playwright.chromium.launch(channel="chrome", headless=True)
    for width in expected:
        page = browser.new_page(viewport={"width": width, "height": 580}, device_scale_factor=1)
        page.goto(page_file.as_uri())
        results[width] = page.get_by_role("img", name="Illustrative warehouse view").evaluate(
            """async img => {
                await img.decode();
                const box = img.getBoundingClientRect();
                return {
                    file: new URL(img.currentSrc).pathname.split("/").at(-1),
                    natural: [img.naturalWidth, img.naturalHeight],
                    ratio: box.width / box.height
                };
            }"""
        )
        page.close()
    browser_version = browser.version
    browser.close()

print(json.dumps({"mode": mode, "browser": browser_version, "viewports": results}))
for width, crop in expected.items():
    observation = results[width]
    expected_width, expected_height, _ = crops[crop]
    assert observation["file"] == f"{crop}.png", f"Wrong crop at {width} CSS pixels"
    assert observation["natural"] == [expected_width, expected_height]
    assert abs(observation["ratio"] - expected_width / expected_height) < 0.01
```

```powershell
python verify_picture_sources.py broad-first
python verify_picture_sources.py specific-first
```

- `broad-first` exits 1. At 390 and 640 CSS pixels, Chrome selects the tablet crop.
- `specific-first` exits 0. The mobile crop matches through 640 px, the tablet crop matches through 1024 px, and the wider viewport uses the fallback. Each rendered ratio matches the decoded crop.

# Verify a Browser Download Name

Save the Python block as `verify_download.py` in a disposable folder. Use a Python environment with Playwright and installed Chrome. Each test starts its own loopback HTTP server on a free port and exercises a regular download link. The body is the same synthetic CSV in both modes.

```console
python verify_download.py fallback
python verify_download.py utf8
```

The fallback run should exit 1 because the browser suggests the ASCII name even though it received the right bytes. The UTF-8 run should exit 0 with the intended name. The fallback is still present in the corrected header for clients that use it.

```python
import argparse
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from importlib.metadata import version
from pathlib import Path
from threading import Thread
from urllib.parse import quote

from playwright.sync_api import sync_playwright


CSV = b"day,count\r\n1,42\r\n"
ASCII_NAME = "report.csv"
UNICODE_NAME = "r\u00e9sum\u00e9.csv"


def handler(mode):
    fallback = f'attachment; filename="{ASCII_NAME}"'
    extended = f"filename*=UTF-8''{quote(UNICODE_NAME, safe='')}"
    disposition = fallback if mode == "fallback" else f"{fallback}; {extended}"

    class DownloadHandler(BaseHTTPRequestHandler):
        def do_GET(self):
            if self.path == "/":
                self.respond(
                    "text/html; charset=utf-8",
                    b'<!doctype html><title>Export</title><a href="/report">Download report</a>',
                )
            elif self.path == "/report":
                self.respond("text/csv; charset=utf-8", CSV, disposition)
            else:
                self.send_error(404)

        def respond(self, media_type, body, disposition=None):
            self.send_response(200)
            self.send_header("Content-Type", media_type)
            self.send_header("Content-Length", str(len(body)))
            if disposition is not None:
                self.send_header("Content-Disposition", disposition)
            self.end_headers()
            self.wfile.write(body)

    return DownloadHandler


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("mode", choices=("fallback", "utf8"))
    mode = parser.parse_args().mode
    with ThreadingHTTPServer(("127.0.0.1", 0), handler(mode)) as server:
        server_thread = Thread(target=server.serve_forever)
        server_thread.start()
        url = f"http://127.0.0.1:{server.server_port}"
        try:
            with sync_playwright() as playwright:
                browser = playwright.chromium.launch(channel="chrome", headless=True)
                try:
                    print(f"Playwright {version('playwright')}; Chrome {browser.version}")
                    context = browser.new_context(accept_downloads=True)
                    context.route(
                        "**/*",
                        lambda route: route.continue_()
                        if route.request.url.startswith(f"{url}/")
                        else route.abort(),
                    )
                    page = context.new_page()
                    page.goto(url, timeout=5000)
                    response = page.request.get(f"{url}/report")
                    header = response.headers["content-disposition"]
                    assert response.body() == CSV
                    assert f'filename="{ASCII_NAME}"' in header
                    if mode == "utf8":
                        assert f"filename*=UTF-8''{quote(UNICODE_NAME, safe='')}" in header
                    with page.expect_download(timeout=5000) as event:
                        page.get_by_role("link", name="Download report").click()
                    download = event.value
                    suggested = download.suggested_filename
                    assert download.failure() is None
                    assert Path(download.path()).read_bytes() == CSV
                finally:
                    browser.close()
        finally:
            server.shutdown()
            server_thread.join()
    print(f"{mode}: bytes={len(CSV)} header={header!r}")
    print(f"Suggested={ascii(suggested)} expected={ascii(UNICODE_NAME)}")
    return int(suggested != UNICODE_NAME)


if __name__ == "__main__":
    raise SystemExit(main())
```

The ASCII-only response deliberately lacks the localized name. The corrected response sends one fallback and one extended parameter. The test inspects Chrome's suggestion before any filesystem renaming and verifies the downloaded bytes. A client that recognizes only the fallback still has a meaningful filename available, though this fixture does not run that client.

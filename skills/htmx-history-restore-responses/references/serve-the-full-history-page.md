# Serve the full page on a history cache miss

Save as `verify_history.py` and run with Python 3.11 or later. The fixture starts an ephemeral loopback HTTP server using only the standard library. The requests model htmx headers and direct navigation. They exercise the server contract independently of browser behavior.

```python
import argparse
import json
from contextlib import closing
from html.parser import HTMLParser
from http.client import HTTPConnection
from threading import Thread
from wsgiref.simple_server import WSGIRequestHandler, make_server


FRAGMENT = '<main id="results">Synthetic results</main>'
FULL = f'<!doctype html><html><head><title>Results</title></head><body>{FRAGMENT}</body></html>'
VARIANTS = {"hx-request", "hx-history-restore-request"}


class QuietHandler(WSGIRequestHandler):
    def log_message(self, format, *args):
        pass


class Document(HTMLParser):
    def __init__(self):
        super().__init__()
        self.has_page = False
        self.has_results = False

    def handle_starttag(self, tag, attrs):
        self.has_page |= tag == "html"
        self.has_results |= tag == "main" and dict(attrs).get("id") == "results"


def app_for(hx_only):
    def app(environ, start_response):
        hx = environ.get("HTTP_HX_REQUEST", "").lower() == "true"
        restoring = environ.get("HTTP_HX_HISTORY_RESTORE_REQUEST", "").lower() == "true"
        partial = hx and (hx_only or not restoring)
        body = (FRAGMENT if partial else FULL).encode()
        start_response("200 OK", [
            ("Content-Type", "text/html; charset=utf-8"),
            ("Content-Length", str(len(body))),
            ("Vary", "HX-Request, HX-History-Restore-Request"),
        ])
        return [body]

    return app


def response_for(port, request_headers):
    with closing(HTTPConnection("127.0.0.1", port, timeout=3)) as client:
        client.request("GET", "/results", headers=request_headers)
        reply = client.getresponse()
        assert reply.status == 200
        page = Document()
        page.feed(reply.read().decode())
        page.close()
        assert page.has_results
        vary = {field.strip().lower() for field in reply.getheader("Vary", "").split(",")}
        assert VARIANTS.issubset(vary)
        return "full" if page.has_page else "fragment"


def verify(hx_only):
    requests = {
        "direct": {},
        "fragment": {"HX-Request": "true"},
        "restore_with_hx": {"HX-Request": "true", "HX-History-Restore-Request": "true"},
        "restore_without_hx": {"HX-History-Restore-Request": "true"},
    }
    with make_server("127.0.0.1", 0, app_for(hx_only), handler_class=QuietHandler) as server:
        service = Thread(target=server.serve_forever, kwargs={"poll_interval": 0.05})
        service.start()
        try:
            observed = {name: response_for(server.server_port, headers) for name, headers in requests.items()}
        finally:
            server.shutdown()
            service.join()

    print(json.dumps(observed), flush=True)
    assert observed == {
        "direct": "full", "fragment": "fragment", "restore_with_hx": "full", "restore_without_hx": "full",
    }, "history restore needs full HTML"


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--hx-request-only", action="store_true")
    options = parser.parse_args()
    verify(options.hx_request_only)
```

```text
python verify_history.py --hx-request-only
python verify_history.py
```

The first command deliberately fails because a restore request carrying both headers receives a fragment. The corrected mode returns a full document for both restore forms and for direct navigation. The ordinary fragment GET still returns the swap content, and every response declares the two representation headers in `Vary`.

# Keep a wide table inside its own scroller

Use Python 3.11 with `playwright==1.65.2` and an installed Chrome. Save as `verify_table_scroll.py`. The fixture loads its inline markup locally and uses actual browser viewport dimensions.

```python
import argparse
import json

from playwright.sync_api import sync_playwright

parser = argparse.ArgumentParser()
parser.add_argument("mode", choices=("expanded-track", "fixed-track"))
mode = parser.parse_args().mode
track = "1fr" if mode == "expanded-track" else "minmax(0, 1fr)"
html = """
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>
  * { box-sizing: border-box; }
  body { margin: 0; color: #15243b; font: 16px system-ui; }
  .layout { display: grid; grid-template-columns: 4.5rem TRACK; gap: 1rem;
            padding: .75rem; max-inline-size: 72rem; margin-inline: auto; }
  aside { background: #ecf1f6; padding: .5rem; }
  .toolbar { display: flex; flex-wrap: wrap; justify-content: space-between;
             align-items: center; gap: .5rem; margin-block-end: 1rem; }
  h1 { margin: 0; font-size: 1.25rem; }
  button { font: inherit; padding: .45rem .6rem; }
  .table-scroll { overflow-x: auto; border: 1px solid #a8b7ca; }
  .table-scroll:focus-visible { outline: 2px solid #2446ac; outline-offset: 2px; }
  table { border-collapse: collapse; width: 100%; min-inline-size: 38rem; }
  caption, th, td { padding: .55rem .75rem; text-align: start; }
  th { background: #e4eaf3; }
</style>
<div class="layout">
  <aside>Stock</aside>
  <main>
    <div class="toolbar">
      <h1>Warehouse</h1><button id="export">Export report</button>
    </div>
    <div id="scroller" class="table-scroll" role="region"
         aria-labelledby="inventory-caption" tabindex="0">
      <table>
        <caption id="inventory-caption">Inventory</caption>
        <thead><tr>
          <th scope="col">Item</th><th scope="col">Bin</th>
          <th scope="col">On hand</th><th scope="col">Reserved</th>
          <th scope="col" id="last-column">Reorder point</th>
        </tr></thead>
        <tbody><tr><th scope="row">Packing tape</th>
          <td>B-104</td><td>81</td><td>18</td><td>25</td>
        </tr></tbody>
      </table>
    </div>
  </main>
</div>
""".replace("TRACK", track)

results = []
with sync_playwright() as playwright:
    browser = playwright.chromium.launch(channel="chrome", headless=True)
    for width in (320, 360, 1280):
        page = browser.new_page(viewport={"width": width, "height": 720})
        page.set_content(html)
        region = page.get_by_role("region", name="Inventory")
        metrics = region.evaluate("""region => ({
          viewport: document.documentElement.clientWidth,
          documentWidth: document.documentElement.scrollWidth,
          regionWidth: region.clientWidth,
          innerWidth: region.scrollWidth,
          exportRight: document.querySelector("#export").getBoundingClientRect().right
        })""")
        metrics["keyboard_reached_scroller"] = False
        metrics["keyboard_scrolled"] = False
        metrics["far_column_in_view"] = False
        if metrics["innerWidth"] > metrics["regionWidth"]:
            page.get_by_role("button", name="Export report").focus()
            page.keyboard.press("Tab")
            metrics["keyboard_reached_scroller"] = page.evaluate(
                "document.activeElement.id === 'scroller'"
            )
            page.keyboard.press("ArrowRight")
            page.wait_for_function("document.querySelector('#scroller').scrollLeft > 0")
            metrics["keyboard_scrolled"] = True
            metrics["far_column_in_view"] = region.evaluate("""region => {
              region.scrollLeft = region.scrollWidth;
              const last = document.querySelector("#last-column").getBoundingClientRect();
              return last.right <= region.getBoundingClientRect().right + 1;
            }""")
        results.append(metrics)
        page.close()
    browser_version = browser.version
    browser.close()

print(json.dumps({"mode": mode, "browser": browser_version, "viewports": results}))
assert all(row["documentWidth"] <= row["viewport"] for row in results), "Page overflow"
assert all(row["exportRight"] <= row["viewport"] for row in results), "Primary action is clipped"
for row in results[:2]:
    assert row["innerWidth"] > row["regionWidth"]
    assert row["keyboard_reached_scroller"] and row["keyboard_scrolled"]
    assert row["far_column_in_view"]
assert results[-1]["innerWidth"] == results[-1]["regionWidth"]
```

```powershell
python verify_table_scroll.py expanded-track
python verify_table_scroll.py fixed-track
```

- `expanded-track` exits 1 because the page overflows at narrow widths.
- `fixed-track` exits 0. The outer layout fits, the export button remains in view, and the table's scroller is keyboard reachable. The wide viewport shows the complete table without internal horizontal scrolling.

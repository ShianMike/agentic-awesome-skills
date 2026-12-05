# Resolve a semantic token inside a nested theme

Use Python 3.11, `playwright==1.65.2` and installed Chrome. Save as `verify_theme_scope.py`. The fixture checks the semantic role and rendered foreground as a theme is toggled.

```python
import argparse
import json

from playwright.sync_api import sync_playwright

parser = argparse.ArgumentParser()
parser.add_argument("mode", choices=("root-alias", "scoped-alias"))
mode = parser.parse_args().mode

html = """
<meta charset="utf-8">
<style>
  :root { --palette-accent: rgb(36, 59, 153); --action-ink: var(--palette-accent); }
  .night { --palette-accent: rgb(174, 190, 255); background: #162038; }
  SCOPED_RULE
  body { font: 16px system-ui; margin: 2rem; background: #f5f7fa; }
  section { padding: 1rem; margin-block: .75rem; }
  button { font: inherit; color: var(--action-ink); background: transparent;
           padding: .5rem .75rem; border: 1px solid currentColor; }
</style>
<section><button id="outside">View overview</button></section>
<section id="theme" class="night"><button id="inside">View settings</button></section>
""".replace(
    "SCOPED_RULE",
    ".night { --action-ink: var(--palette-accent); }" if mode == "scoped-alias" else "",
)

with sync_playwright() as playwright:
    browser = playwright.chromium.launch(channel="chrome", headless=True)
    page = browser.new_page()
    page.set_content(html)

    def measure(selector):
        return page.locator(selector).evaluate("""el => {
          const style = getComputedStyle(el);
          return {
            palette: style.getPropertyValue("--palette-accent").trim(),
            action: style.getPropertyValue("--action-ink").trim(),
            rendered: style.color
          };
        }""")

    scoped = measure("#inside")
    page.locator("#theme").evaluate("el => el.classList.remove('night')")
    restored = measure("#inside")
    page.locator("#theme").evaluate("el => el.classList.add('night')")
    reapplied = measure("#inside")
    outside = measure("#outside")
    browser_version = browser.version
    browser.close()

print(json.dumps({
    "mode": mode, "browser": browser_version, "scoped": scoped,
    "restored": restored, "reapplied": reapplied, "outside": outside,
}))
light, dark = "rgb(36, 59, 153)", "rgb(174, 190, 255)"
assert scoped["palette"] == dark
assert scoped["action"] == scoped["rendered"] == dark, "The alias retained the outer color"
assert reapplied == scoped
assert restored == outside == {"palette": light, "action": light, "rendered": light}
```

```powershell
python verify_theme_scope.py root-alias
python verify_theme_scope.py scoped-alias
```

- `root-alias` exits 1. The nested palette changed, while the inherited action color and the button's foreground kept the root theme value.
- `scoped-alias` exits 0. The nested button follows its local palette. Removing and restoring the theme updates that button, and the outside button keeps its root value.

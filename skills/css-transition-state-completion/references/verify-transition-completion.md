# Verify a disclosure after a skipped or canceled exit

An open filter panel has an opacity transition unless the browser reports reduced motion. Closing moves focus to the trigger, marks the panel inert, and eventually applies `hidden`. The baseline waits for `transitionend` to apply `hidden`. The corrected handler inspects the actual transition and guards the completion against newer actions.

Save the Python block as `verify_transition_completion.py`. Run both modes with Python, Playwright, and installed Chrome.

```text
python verify_transition_completion.py event-only
python verify_transition_completion.py active-transition
```

```python
import argparse
import json
import platform
from importlib.metadata import version

from playwright.sync_api import sync_playwright


FIXTURE = """<!doctype html>
<html lang="en" data-mode="__MODE__">
<meta charset="utf-8">
<title>Filter panel exit fixture</title>
<style>
  #filters { opacity: 1; }
  #filters[data-closing] { opacity: 0; }
  @media (prefers-reduced-motion: no-preference) {
    #filters { transition: opacity 10s linear; }
  }
</style>
<button id="trigger" type="button" aria-controls="filters" aria-expanded="true">
  Filters
</button>
<section id="filters" aria-label="Filter choices">
  <button id="close" type="button">Close filters</button>
</section>
<script>
const panel = document.querySelector('#filters');
const trigger = document.querySelector('#trigger');
let operation = 0;
window.exitTransitions = () => panel.getAnimations().filter(animation =>
  animation instanceof CSSTransition && animation.effect?.target === panel &&
  animation.transitionProperty === 'opacity'
);

function closePanel() {
  const closing = ++operation;
  trigger.setAttribute('aria-expanded', 'false');
  trigger.focus();
  panel.inert = true;
  panel.dataset.closing = '';
  function finish() {
    if (operation === closing) panel.hidden = true;
  }
  if (document.documentElement.dataset.mode === 'event-only') {
    panel.addEventListener('transitionend', finish, { once: true });
    return;
  }
  const exits = window.exitTransitions();
  if (exits.length === 0) {
    finish();
  } else {
    Promise.allSettled(exits.map(transition => transition.finished)).then(finish);
  }
}

trigger.addEventListener('click', () => {
  if (trigger.getAttribute('aria-expanded') === 'true') {
    closePanel();
    return;
  }
  operation += 1;
  panel.hidden = false;
  panel.inert = false;
  delete panel.dataset.closing;
  trigger.setAttribute('aria-expanded', 'true');
});
document.querySelector('#close').addEventListener('click', closePanel);
</script>
</html>"""


def observe(context, mode, case):
    page = context.new_page()
    page.set_content(FIXTURE.replace("__MODE__", mode))
    panel = page.locator("#filters")
    panel.evaluate("element => getComputedStyle(element).opacity")
    page.get_by_role("button", name="Close filters").press("Enter")
    during_exit = panel.evaluate("element => ({ hidden: element.hidden, inert: element.inert })")
    transition_count = page.evaluate("window.exitTransitions().length")
    if case == "normal":
        page.evaluate("window.exitTransitions().forEach(animation => animation.finish())")
        page.wait_for_function("document.querySelector('#filters').hidden")
    elif case == "reopen":
        page.get_by_role("button", name="Filters", exact=True).click()
    elif case == "cancel":
        page.evaluate("window.exitTransitions().forEach(animation => animation.cancel())")
    page.evaluate("new Promise(resolve => requestAnimationFrame(() => requestAnimationFrame(resolve)))")
    state = panel.evaluate("""element => ({
        hidden: element.hidden, inert: element.inert,
        expanded: document.querySelector('#trigger').getAttribute('aria-expanded'),
        focus: document.activeElement.id
    })""")
    return {"transitions": transition_count, "during_exit": during_exit, **state}


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("mode", choices=("event-only", "active-transition"))
    mode = parser.parse_args().mode
    failed = []
    with sync_playwright() as playwright:
        browser = playwright.chromium.launch(channel="chrome", headless=True)
        print(f"Python {platform.python_version()}, Playwright {version('playwright')}, Chrome {browser.version}")
        for case in ("normal", "reduced", "cancel", "reopen"):
            motion = "reduce" if case == "reduced" else "no-preference"
            with browser.new_context(offline=True, reduced_motion=motion) as context:
                observed = observe(context, mode, case)
            reopening = case == "reopen"
            immediate = case == "reduced"
            expected = {
                "transitions": 0 if immediate else 1,
                "during_exit": {"hidden": immediate, "inert": True},
                "hidden": not reopening,
                "inert": not reopening,
                "expanded": "true" if reopening else "false",
                "focus": "trigger",
            }
            matched = observed == expected
            print(json.dumps({"case": case, "matched": matched, "observed": observed}))
            if not matched:
                failed.append(case)
                print(json.dumps({"case": case, "expected": expected}))
        browser.close()
    print(json.dumps({"failed": failed}))
    return int(bool(failed))


if __name__ == "__main__":
    raise SystemExit(main())
```

The event-only handler exits 1. It closes after normal completion and does not hide a reopened panel, but the reduced and canceled paths leave the inert panel unhidden. The corrected handler exits 0. It hides skipped motion immediately, settles a canceled close while it is current, and leaves a reopened panel visible. Focus returns to the trigger in every case.

The test controls transition completion through Web Animations, so it checks state without waiting for the authored duration. The deliberately long transition makes the reopen and cancellation actions occur while the exit is active.

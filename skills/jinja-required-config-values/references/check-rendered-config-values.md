# Keep intentional values while rejecting missing inputs

Use Python 3.11 with `Jinja2==3.1.6`. Save as `verify_required_values.py`. It renders only a synthetic template and compares parsed JSON objects.

```python
import argparse
import json

from jinja2 import Environment, StrictUndefined, Undefined, UndefinedError

parser = argparse.ArgumentParser()
parser.add_argument("mode", choices=("permissive", "truthy-defaults", "fixed"))
mode = parser.parse_args().mode

undefined_policy = Undefined if mode == "permissive" else StrictUndefined
environment = Environment(undefined=undefined_policy)
template = environment.from_string(
    """{
      "queue": {{ queue | string | tojson }},
      "retries": {{ retries | default(3, replace_falsy) | tojson }},
      "enabled": {{ enabled | default(true, replace_falsy) | tojson }}
    }"""
)

queue_name = 'queue "alpha"'
contexts = {
    "missing": {},
    "defaults": {"queue": queue_name},
    "explicit": {"queue": queue_name, "retries": 0, "enabled": False},
}
observed = {}
for label, context in contexts.items():
    try:
        output = template.render(**context, replace_falsy=(mode == "truthy-defaults"))
    except UndefinedError as error:
        observed[label] = {"error": type(error).__name__}
    else:
        observed[label] = json.loads(output)

print(json.dumps({"mode": mode, "observed": observed}))
assert observed["missing"] == {"error": "UndefinedError"}, "Missing queue was silently rendered"
assert observed["defaults"] == {"queue": queue_name, "retries": 3, "enabled": True}
assert observed["explicit"] == {
    "queue": queue_name,
    "retries": 0,
    "enabled": False,
}, "Explicit values were replaced by defaults"
assert type(observed["explicit"]["retries"]) is int
assert type(observed["explicit"]["enabled"]) is bool
```

```powershell
python verify_required_values.py permissive
python verify_required_values.py truthy-defaults
python verify_required_values.py fixed
```

- `permissive` exits 1 after rendering a missing queue as an empty string.
- `truthy-defaults` exits 1 after turning an explicit zero and false into the fallback values.
- `fixed` exits 0. The missing queue raises `UndefinedError`, omitted optional settings use defaults, and explicit values retain their JSON types.

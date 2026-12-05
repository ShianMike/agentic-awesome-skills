# Update the owning DataFrame

Save this as `verify_assignment.py` in a scratch environment using pandas 3.1.1. It captures the warning category and checks real output values. The two replacement entries are in reverse index order.

```python
import argparse
import json
import warnings

import pandas as pd


def verify(chained):
    frame = pd.DataFrame(
        {"service": ["billing", "storage", "search"],
         "status": pd.Series(["old", "keep", "old"], index=[101, 12, 33], dtype="string")},
        index=[101, 12, 33],
    )
    mask = frame["status"].eq("old")
    snapshot = frame.loc[mask, ["status"]]
    patches = pd.Series(["reindex", "review"], index=[33, 101], dtype="string")

    with warnings.catch_warnings(record=True) as observed:
        warnings.simplefilter("always", pd.errors.ChainedAssignmentError)
        if chained:
            frame["status"][mask] = patches
        else:
            frame.loc[mask, "status"] = patches

    categories = [entry.category.__name__ for entry in observed]
    actual = frame["status"].to_dict()
    print(json.dumps({"pandas": pd.__version__, "status": actual, "warnings": categories}), flush=True)
    assert actual == {101: "review", 12: "keep", 33: "reindex"}, "update must reach the owning frame"
    assert categories == []
    assert snapshot["status"].to_dict() == {101: "old", 33: "old"}
    assert pd.api.types.is_string_dtype(frame["status"])


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--chained", action="store_true")
    options = parser.parse_args()
    verify(options.chained)
```

```text
python verify_assignment.py --chained
python verify_assignment.py
```

The first command should emit `ChainedAssignmentError`, leave both selected rows at `old`, and fail. The direct assignment updates labels 101 and 33 in the parent, leaves label 12 at `keep`, and preserves the earlier filtered snapshot.

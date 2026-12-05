# Enrich only known keys

Save as `verify_left_merge.py` in a scratch Python environment with pandas 3.1.1. Both the pandas and SQLite queries use the same four left rows and the same lookup. Missing keys are represented explicitly.

```python
import argparse
from contextlib import closing
import json
import sqlite3

import pandas as pd


EVENTS = [(11, 7), (12, None), (13, 42), (14, None)]
LOOKUP = [(7, "paid"), (None, "unresolved-customer")]


def sqlite_result():
    with closing(sqlite3.connect(":memory:")) as db:
        db.execute("CREATE TABLE events (event_id INTEGER, customer_id INTEGER)")
        db.execute("CREATE TABLE lookup (customer_id INTEGER, tier TEXT)")
        db.executemany("INSERT INTO events VALUES (?, ?)", EVENTS)
        db.executemany("INSERT INTO lookup VALUES (?, ?)", LOOKUP)
        return db.execute("""
            SELECT events.event_id, lookup.tier
            FROM events LEFT JOIN lookup ON events.customer_id = lookup.customer_id
            ORDER BY events.event_id
        """).fetchall()


def frames():
    left = pd.DataFrame({
        "event_id": [event for event, _ in EVENTS],
        "customer_id": pd.array([key for _, key in EVENTS], dtype="Int64"),
    })
    right = pd.DataFrame({
        "customer_id": pd.array([key for key, _ in LOOKUP], dtype="Int64"),
        "tier": [tier for _, tier in LOOKUP],
    })
    return left, right


def merge(left, right):
    return left.merge(right, on="customer_id", how="left", sort=False,
                      validate="many_to_one", indicator=True)


def verify(merge_null_keys):
    left, right = frames()
    eligible = right if merge_null_keys else right.dropna(subset=["customer_id"])
    merged = merge(left, eligible)
    rows = [(event, None if pd.isna(tier) else tier)
            for event, tier in zip(merged["event_id"], merged["tier"], strict=True)]
    indicators = merged["_merge"].tolist()
    expected = sqlite_result()
    print(json.dumps({"pandas": pd.__version__, "rows": rows, "sql_rows": expected,
                      "indicators": indicators}), flush=True)
    assert merged["event_id"].tolist() == [event for event, _ in EVENTS]
    assert rows == expected, "missing keys must not receive a tier"
    assert indicators == ["both", "left_only", "left_only", "left_only"]

    duplicate = pd.concat([eligible, eligible.iloc[[0]]], ignore_index=True)
    try:
        merge(left, duplicate)
    except pd.errors.MergeError:
        pass
    else:
        raise AssertionError("duplicate known lookup keys must be rejected")


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--merge-null-keys", action="store_true")
    options = parser.parse_args()
    verify(options.merge_null_keys)
```

```text
python verify_left_merge.py --merge-null-keys
python verify_left_merge.py
```

The first command fails after pandas matches both missing left keys against the missing lookup key. The second keeps all four left records, assigns `paid` only to event 11, agrees with SQLite, and rejects a duplicate lookup row for the known key.

# Verify the allowed groups in a categorical report

The report allows the North email channel, South phone channel, and South email channel in that order. North email observed readings totaling 5. South email observed one event with no reading. South phone received no events. The North phone combination is outside the report domain.

Save the Python block as `verify_reporting_groups.py` and use an environment with pandas 3.x. Run the five cases from the scratch directory.

```text
python verify_reporting_groups.py default
python verify_reporting_groups.py all-categories
python verify_reporting_groups.py domain
python verify_reporting_groups.py empty
python verify_reporting_groups.py unexpected
```

```python
import argparse
import json
import platform

import pandas as pd


KEYS = ["region", "channel"]
DOMAIN = pd.MultiIndex.from_tuples(
    [("north", "email"), ("south", "phone"), ("south", "email")],
    names=KEYS,
)
EXPECTED = [["north", "email", 2, 5], ["south", "phone", 0, 0],
            ["south", "email", 1, None]]


def source_rows(mode):
    records = [("south", "email", None), ("north", "email", 4), ("north", "email", 1)]
    if mode == "empty":
        records = []
    if mode == "unexpected":
        records.append(("north", "phone", 9))
    frame = pd.DataFrame(records, columns=[*KEYS, "amount"])
    for key, values in (("region", ["north", "south"]), ("channel", ["email", "phone"])):
        frame[key] = pd.Categorical(frame[key], categories=values)
    frame["amount"] = frame["amount"].astype("Int64")
    return frame


def aggregate(groups):
    report = groups.size().rename("event_count").to_frame()
    report["total"] = groups["amount"].sum(min_count=1)
    return report


def align(report):
    outside_domain = report.index.difference(DOMAIN, sort=False)
    if len(outside_domain):
        raise ValueError(f"unexpected report groups: {outside_domain.to_list()!r}")
    aligned = report.reindex(DOMAIN)
    no_events = aligned["event_count"].isna()
    aligned.loc[no_events, "total"] = 0
    aligned["event_count"] = aligned["event_count"].fillna(0).astype("int64")
    return aligned


def records(report):
    return [[region, channel, int(count), None if pd.isna(total) else int(total)]
            for (region, channel), count, total in report.itertuples(name=None)]


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("mode", choices=(
        "default", "all-categories", "domain", "empty", "unexpected",
    ))
    mode = parser.parse_args().mode
    frame = source_rows(mode)
    print(f"Python {platform.python_version()}, pandas {pd.__version__}")
    if mode == "default":
        report = aggregate(frame.groupby(KEYS, dropna=False))
    else:
        report = aggregate(frame.groupby(KEYS, observed=mode != "all-categories", dropna=False))

    if mode in {"domain", "empty", "unexpected"}:
        try:
            report = align(report)
        except ValueError as error:
            if mode != "unexpected" or "('north', 'phone')" not in str(error):
                raise
            print(error)
            return 0
    if mode == "unexpected":
        raise AssertionError("the unexpected group was dropped without reporting it")

    observed = records(report)
    expected = [[*pair, 0, 0] for pair in DOMAIN] if mode == "empty" else EXPECTED
    print(json.dumps({"observed": observed, "expected": expected}))
    return int(observed != expected)


if __name__ == "__main__":
    raise SystemExit(main())
```

- `default` exits 1 because the allowed South phone group is missing.
- `all-categories` exits 1 because the North phone group appears even though it is forbidden.
- `domain` exits 0 with exactly the declared order. South phone has a count and total of zero. South email has one event and a missing total.
- `empty` exits 0 with one zero row per allowed combination.
- `unexpected` exits 0 after checking the diagnostic for a received North phone record.

This fixture checks the counts and totals in memory. It does not write a report, handle revised dimension tables, or establish missingness rules for other metrics.

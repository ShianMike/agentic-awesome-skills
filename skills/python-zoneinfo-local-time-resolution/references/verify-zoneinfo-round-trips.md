# Verify ZoneInfo wall times through UTC

The fixture compares attaching a zone directly with validating both folds through UTC. Use CPython 3.11 with the first-party `tzdata` package installed when the system lacks IANA data. For reproducibility with the package on Windows PowerShell, set `$env:PYTHONTZPATH = ''` in the test shell.

Save the Python block as `verify_zoneinfo_resolution.py`. Run both commands from a scratch directory.

```text
python verify_zoneinfo_resolution.py attach-only
python verify_zoneinfo_resolution.py round-trip
```

```python
import argparse
import json
import platform
from datetime import datetime, timezone
from importlib.metadata import PackageNotFoundError, version
from zoneinfo import TZPATH, ZoneInfo


def possible_instants(wall, zone):
    if wall.tzinfo is not None:
        raise ValueError("pass a naive wall time and a separate zone")
    instants = set()
    for fold in (0, 1):
        local = wall.replace(tzinfo=zone, fold=fold)
        instant = local.astimezone(timezone.utc)
        round_trip = instant.astimezone(zone).replace(tzinfo=None, fold=0)
        if round_trip == wall:
            instants.add(instant)
    return sorted(instants)


def resolve(wall, zone, choice="reject"):
    if choice not in {"reject", "earlier", "later"}:
        raise ValueError("invalid ambiguity policy")
    instants = possible_instants(wall, zone)
    if not instants:
        raise ValueError("nonexistent local time")
    if len(instants) == 1:
        return instants[0]
    if choice == "reject":
        raise ValueError("ambiguous local time")
    return instants[0] if choice == "earlier" else instants[-1]


def utc_strings(instants):
    return [item.isoformat(timespec="minutes").replace("+00:00", "Z") for item in instants]


def resolution(wall, zone, choice):
    try:
        return utc_strings([resolve(wall, zone, choice)])[0]
    except ValueError as error:
        return str(error)


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("mode", choices=("attach-only", "round-trip"))
    mode = parser.parse_args().mode
    try:
        tzdata_version = version("tzdata")
    except PackageNotFoundError:
        tzdata_version = None
    print(json.dumps({"python": platform.python_version(),
                      "tzdata_installed": tzdata_version, "tzpath": list(TZPATH)}))
    new_york = ZoneInfo("America/New_York")
    lord_howe = ZoneInfo("Australia/Lord_Howe")
    repeated = datetime(2024, 11, 3, 1, 30)
    skipped = datetime(2024, 3, 10, 2, 30)
    cases = [
        ("ordinary", datetime(2024, 3, 11, 2, 30), new_york, ["2024-03-11T06:30Z"]),
        ("new-york-gap", skipped, new_york, []),
        ("new-york-fold", repeated, new_york, ["2024-11-03T05:30Z", "2024-11-03T06:30Z"]),
        ("lord-howe-gap", datetime(2024, 10, 6, 2, 15), lord_howe, []),
        ("lord-howe-fold", datetime(2024, 4, 7, 1, 45), lord_howe,
         ["2024-04-06T14:45Z", "2024-04-06T15:15Z"]),
    ]
    failed = []
    for label, wall, zone, expected in cases:
        if mode == "attach-only":
            instants = [wall.replace(tzinfo=zone).astimezone(timezone.utc)]
        else:
            instants = possible_instants(wall, zone)
        observed = utc_strings(instants)
        print(json.dumps({"case": label, "expected": expected, "observed": observed}))
        if observed != expected:
            failed.append(label)

    if mode == "round-trip":
        choices = {
            "gap": resolution(skipped, new_york, "reject"),
            "fold": resolution(repeated, new_york, "reject"),
            "earlier": resolution(repeated, new_york, "earlier"),
            "later": resolution(repeated, new_york, "later"),
        }
        print(json.dumps({"choices": choices}))
        assert choices == {"gap": "nonexistent local time", "fold": "ambiguous local time",
                           "earlier": "2024-11-03T05:30Z", "later": "2024-11-03T06:30Z"}
        assert resolve(datetime(2024, 3, 11, 2, 30), new_york) == datetime(
            2024, 3, 11, 6, 30, tzinfo=timezone.utc
        )
    print(json.dumps({"failed": failed}))
    return int(bool(failed))


if __name__ == "__main__":
    raise SystemExit(main())
```

The attach-only baseline exits 1. It returns an instant for both skipped times and a single instant for both repeated times. The round-trip mode exits 0. It finds no candidates for either gap, two distinct candidates for either fold, and one for the ordinary time. The resolver rejects missing and ambiguous input by default and returns the exact New York instant under each explicit choice.

The fixture covers known transitions in two zones. It does not recalculate future recurring schedules, change any stored values, or treat a fixed offset as a time zone.

# Verify ZoneInfo wall times through UTC

The fixture compares attaching a zone directly with validating both folds through UTC. Use CPython 3.11 or later and install the first-party `tzdata` package if the system lacks IANA data. By default, `ZoneInfo` looks for system zone files and falls back to the package. Set the Python process's `PYTHONTZPATH` to an empty value to select the package explicitly. Use the same package version as the service when comparing its output.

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
    return [item.isoformat().replace("+00:00", "Z") for item in instants]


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
    precise = datetime(2024, 3, 11, 2, 30, 45, 123456)
    cases = [
        ("ordinary", datetime(2024, 3, 11, 2, 30), new_york, ["2024-03-11T06:30:00Z"]),
        ("precise", precise, new_york, ["2024-03-11T06:30:45.123456Z"]),
        ("new-york-gap", skipped, new_york, []),
        ("new-york-fold", repeated, new_york, ["2024-11-03T05:30:00Z", "2024-11-03T06:30:00Z"]),
        ("lord-howe-gap", datetime(2024, 10, 6, 2, 15), lord_howe, []),
        ("lord-howe-fold", datetime(2024, 4, 7, 1, 45), lord_howe,
         ["2024-04-06T14:45:00Z", "2024-04-06T15:15:00Z"]),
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
            "precise": resolution(precise, new_york, "reject"),
        }
        print(json.dumps({"choices": choices}))
        assert choices == {"gap": "nonexistent local time", "fold": "ambiguous local time",
                           "earlier": "2024-11-03T05:30:00Z",
                           "later": "2024-11-03T06:30:00Z",
                           "precise": "2024-03-11T06:30:45.123456Z"}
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

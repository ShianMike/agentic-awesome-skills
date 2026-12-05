---
name: python-zoneinfo-local-time-resolution
description: "Resolve Python wall-clock times with zoneinfo. Detect missing and repeated local times, choose an explicit ambiguity policy, and verify UTC round trips."
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [python, datetime, timezones, scheduling]
---

# Resolve Local Times with Python ZoneInfo

## Overview

Resolve a user-entered local date and time into a UTC instant only after checking if the clock time occurred and whether it occurred twice.

## When to Use

- A Python scheduler accepts a local time that the clock skipped or chooses the first occurrence of a repeated time silently.
- A UI sends a local date and time with an IANA zone and the backend needs to confirm the exact instant.
- Code attaches `ZoneInfo` with `replace(tzinfo=...)` and treats the result as proof that the input is valid.

## Identify the clock-time contract

1. Distinguish a date, a local wall time tied to an IANA time zone, and an already specified instant. Apply this workflow to the local wall-time input. Keep the zone identifier separately from any observed offset.
2. Check which time-zone data the deployed Python uses. On Windows, declare or provide the first-party `tzdata` package when the system has no usable IANA zone files. Treat an unknown zone as an input or configuration error.
3. Define what the product does with repeated times and gaps. Allow users or a documented scheduling policy to choose between two real instants. For a gap, reject the input or offer a clearly identified replacement under a defined policy.

## Resolve through UTC

- For a naive wall time, attach the desired `ZoneInfo` separately with `fold=0` and `fold=1`. Convert each candidate to UTC and back to the same zone. Keep only candidates whose local components match the input.
- Deduplicate the surviving UTC instants. Zero candidates means the local time was skipped. One identifies a unique instant. Two means the wall time repeats. Compare or deduplicate the UTC instants because same-zone datetime comparisons can ignore `fold`.
- For a recurring local appointment, derive each target calendar date and resolve its wall time using the same policy. For an elapsed duration, do arithmetic on the UTC instant as appropriate. Save the original zone and scheduling rules when the application needs to reproduce a wall-time choice.

## Examples

Run [the UTC round-trip fixture](references/verify-zoneinfo-round-trips.md). It checks ordinary times, skipped and repeated times in New York, and half-hour transitions on Lord Howe Island.

## Limitations

- The fixture uses the local time-zone data selected by `ZoneInfo`. It reports the search path and installed `tzdata` version so the run can be compared with the service. It does not parse arbitrary date strings, define a gap adjustment policy, or implement a recurrence engine.
- Time-zone rules can change. Verify against the same time-zone data as the service and retest before upgrading that data.

## Safety and side effects

Use synthetic times to validate the contract before migrating stored times or rescheduling real jobs. Keep the originally entered date, time, and zone available when correcting existing records.

## Sources and related skills

- [Python ZoneInfo and time-zone data](https://docs.python.org/3.11/library/zoneinfo.html)
- [PEP 495 local time disambiguation](https://peps.python.org/pep-0495/)
- [iCalendar Recurrence Audit](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/icalendar-recurrence-audit/SKILL.md) covers file-level recurrence rules and exceptions.

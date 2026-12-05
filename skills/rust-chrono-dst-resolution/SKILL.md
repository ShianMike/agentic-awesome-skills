---
name: rust-chrono-dst-resolution
description: "Use when Rust Chrono rejects a repeated local time, confuses a daylight-saving gap with a fold, or shifts a daily schedule across an offset change."
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, chrono, chrono-tz, time-zones, daylight-saving, scheduling]
---

# Rust Chrono DST Resolution

## When to Use

- A local date and time in an IANA zone may identify zero, one, or two instants.
- Code calls `.single()` and reports every absent result as a nonexistent time.
- A recurring event drifts by an hour after adding a fixed 24-hour duration.

## Prerequisites

- Record the Chrono, Chrono-TZ, and bundled IANA database versions. The fixture uses an explicit named zone and avoids the host time zone.
- Identify whether the input is a local time for a future occurrence or a timestamp with an existing UTC offset.
- Find the product's rule for missing and repeated times before selecting a default outcome.

## 1. Keep the local mapping result

1. Validate the local date and time separately, and resolve the named zone. An offset in a parsed timestamp locates that instant. It does not determine an IANA zone's future rules.
2. Use `TimeZone::from_local_datetime` and match `LocalResult`, also called `MappedLocalTime`. `Single` holds one instant. `Ambiguous` holds the earlier and later instants. `None` has no usable mapping and can also signal a resolution error outside a known test case.
3. Use `.single()` only when the caller treats every non-unique result the same way. For gap or fold policy, keep the variants distinct until the product rule is applied.

```rust
match zone.from_local_datetime(&wall_time) {
    chrono::LocalResult::Single(instant) => describe_unique(instant),
    chrono::LocalResult::Ambiguous(earlier, later) => describe_fold(earlier, later),
    chrono::LocalResult::None => describe_unmapped(wall_time),
}
```

## 2. Apply scheduling policy explicitly

1. For a fold, let the caller choose, choose a documented earlier or later occurrence, or emit both when the schedule requires it. For a gap, use the product's reject, skip, or shift rule. The size and timing of transitions can vary between zones.
2. For a daily wall-clock schedule, advance the local calendar date, reapply the intended local time, and resolve it in the named zone. A fixed 24-hour duration answers a different scheduling requirement.
3. Store a resolved instant for an occurrence. Keep the zone, local time, and policy for future recurrence or for explaining why an ambiguous time resolved to that instant.

## 3. Verify both transition directions

1. Test an ordinary date, one transition gap, and both candidates in a fold. Assert UTC instants and local times, with expected values independent of the implementation under test.
2. Check a daily occurrence spanning an offset change. Compare the elapsed duration with the intended wall-clock time.
3. Record the IANA database version with the result and re-run relevant fixtures when updating it.

## Example

Run the [gap, fold, and recurrence fixture](references/local-time-gap-fold-and-recurrence.md). It distinguishes the two missing-looking results and checks a 09:00 daily recurrence over a fall-back transition.

## Limitations

- The fixture covers one IANA zone with its bundled rules. It does not cover other transition sizes, historical corrections, or calendar-file recurrence rules.
- Future time-zone rules can change. A fixture passing against a pinned database establishes behavior for that database.

## Safety and Side Effects

- The fixture computes dates in memory. Cargo writes build output and a scratch lockfile.
- Changing how a live schedule resolves gaps or folds can move or duplicate occurrences. Validate historical and upcoming cases in a disposable environment before updating persisted schedules.

## Related Skills and Documentation

- For general Rust work, see [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md).
- For event coordination and calendar records, see [Team Calendar](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/team-calendar/SKILL.md).
- See Chrono's [local time mapping](https://docs.rs/chrono/latest/chrono/offset/type.MappedLocalTime.html), [TimeZone API](https://docs.rs/chrono/latest/chrono/trait.TimeZone.html#method.from_local_datetime), and the [Chrono-TZ crate](https://docs.rs/chrono-tz/latest/chrono_tz/).

---
name: rust-chrono-monthly-date-anchors
description: Prevent a shortened month from shifting later Rust Chrono recurrence dates. Verify month offsets from an immutable anchor and handle date range limits.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-02"
tags: [rust, chrono, calendar, recurrence, testing]
---

# Rust Chrono monthly date anchors

## When to Use

- A monthly schedule starts on the 29th, 30th, or 31st and keeps February's shortened day in later months.
- Code generates a recurrence by repeatedly calling `checked_add_months(Months::new(1))` on the previous occurrence.
- A recurrence fix must preserve the configured day and handle date range limits explicitly.

## Prerequisites

- Identify the original recurrence anchor, the stored occurrence index, and the date type.
- Confirm the policy for shorter months. Common policies are clamping, skipping a month, or always using the target month's last day.
- Collect examples that cross February and a later month where the original day exists.

## Workflow

1. **Reproduce the drift.** Starting on January 31, compute February and March using repeated one-month additions. Chrono uses the target month's last day when the original day is unavailable. Feeding that February result into the next addition carries the smaller day forward.
2. **Keep recurrence inputs separate from realized dates.** Retain the original date or configured day and the month index. When migrating persisted state, obtain the intended anchor from the original schedule or its explicit configuration before regenerating future dates.
3. **Apply month offsets to the original anchor.** For a fixed day clamped in each target month, compute occurrence `n` as `anchor.checked_add_months(Months::new(n))`. Handle `None` according to the application's range policy. A last-day-of-month schedule needs an explicit last-day rule for each month.
4. **Verify the dates and sequence edges.** Check February in leap and common years, the month after February, a 30-day month, a zero-count request, and an out-of-range date.
5. **Check normal scheduling behavior.** Verify the calculation uses the persisted schedule and correct occurrence index. If a system converts local dates to instants, test its time and zone policy separately.

## Example

Run [Keep the original monthly anchor](references/keep-the-original-monthly-anchor.md). It compares chained month additions against offsets from January 31. The fixture verifies both kinds of February, a 30th-of-month anchor, and the range limit.

## Limitations

- The fixture implements a fixed day with clamping. Other recurrence policies need their own tests and calculation.
- The example operates on `NaiveDate`. A schedule with a time and region needs a separate conversion to an instant.
- The fixture generates a small finite sequence. Bound real requests and choose how callers receive a range error.

## Safety and Side Effects

- Run the example in a scratch Cargo project. It writes build artifacts and uses only fixed synthetic dates.
- Review stored and emitted occurrences before applying a recurrence migration. Confirm which future dates can be recomputed without duplicating queued work.
- Preserve the configured schedule policy when changing calculation order or restoring the anchor.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Team Calendar](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/team-calendar/SKILL.md) for calendar coordination and event records.
- [Chrono NaiveDate::checked_add_months](https://docs.rs/chrono/latest/chrono/struct.NaiveDate.html#method.checked_add_months)
- [Chrono Months](https://docs.rs/chrono/latest/chrono/struct.Months.html)

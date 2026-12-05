---
name: rust-instant-checked-elapsed
description: Detect reversed Rust Instant endpoints before recording elapsed time. Verify checked duration, real zero samples, and an explicitly saturating deadline.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, time, instant, metrics, testing]
---

# Rust checked elapsed time

## When to Use

- A Rust metric records zero after its start and finish instants were reversed.
- A timeout calculation and a latency calculation use the same duration helper with different semantics.
- The caller needs to distinguish a real zero from invalid timestamp order.

## Prerequisites

- Identify the start and finish values, how they are paired, and the clock used by each.
- Decide how the caller handles an invalid measurement, a valid zero, and an expired deadline.
- Create deterministic instants from one base plus a known duration.

## Workflow

1. **Reproduce a reversed pair.** Create an instant and a later offset from it. Calculate elapsed time with the two arguments reversed. On the documented toolchain, `duration_since` yields zero in that case.
2. **Check before recording observed latency.** Use `finish.checked_duration_since(start)` where reverse ordering indicates a dropped or invalid sample. Treat `Some(Duration::ZERO)` as a valid observation and `None` as the caller's rejection case.
3. **Preserve the deadline policy.** Use `deadline.saturating_duration_since(now)` if an expired deadline should have no time remaining. Check exactly-at-deadline and after-deadline inputs.
4. **Verify the source of reversal.** Inspect event pairing, timestamp capture, and processing order before attributing an invalid sample to the platform clock. Preserve the application's policy for reporting invalid pairs.
5. **Validate downstream metrics or scheduling.** Assert recorded samples, rejection counts, and timeout behavior independently. Test duplicate or reordered events when they are possible in the real collection path.

## Example

Run [Distinguish zero from reversed time](references/distinguish-zero-from-reversed-time.md). It compares normal, equal, and reversed endpoints without waiting, then verifies a deadline that intentionally returns zero once it expires.

## Limitations

- The fixture derives instants from one clock reading. Operating-system clock behavior and suspend semantics require platform tests.
- `Instant` measures elapsed time inside its supported context. Persist or exchange wall-clock timestamps via the application's timestamp format.
- The fixture rejects reversed measurements. Other applications need an explicit reconciliation policy for reordered events.

## Safety and Side Effects

- Run the example in a scratch directory. It compiles a local test executable and emits no application metrics.
- Check downstream assumptions before changing how invalid observations affect reports or alerts.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [Instant::checked_duration_since](https://doc.rust-lang.org/std/time/struct.Instant.html#method.checked_duration_since)
- [Instant::saturating_duration_since](https://doc.rust-lang.org/std/time/struct.Instant.html#method.saturating_duration_since)

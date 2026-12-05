# Distinguish repeated and nonexistent local times

Save the two blocks as `Cargo.toml` and `src/main.rs` in a scratch directory. When dependencies are cached, run `cargo generate-lockfile --offline` and `cargo run --locked --offline`. A trusted registry can populate a missing cache with `cargo fetch`.

The fixture uses `America/New_York`. It tests a skipped spring time, both instants for a repeated fall time, and a 09:00 daily schedule across the fall transition.

```toml
[package]
name = "chrono-dst-resolution-check"
version = "0.1.0"
edition = "2024"

[dependencies]
chrono = { version = "=0.4.45", default-features = false, features = ["std"] }
chrono-tz = "=0.10.4"
```

```rust
use chrono::{LocalResult, NaiveDate, NaiveDateTime, TimeDelta, TimeZone, Timelike, Utc};
use chrono_tz::America::New_York;

fn civil(year: i32, month: u32, day: u32, hour: u32, minute: u32) -> NaiveDateTime {
    NaiveDate::from_ymd_opt(year, month, day)
        .unwrap()
        .and_hms_opt(hour, minute, 0)
        .unwrap()
}

fn main() {
    let skipped_time = civil(2026, 3, 8, 2, 30);
    let repeated_time = civil(2026, 11, 1, 1, 30);
    assert_eq!(New_York.from_local_datetime(&skipped_time).single(), None);
    assert_eq!(New_York.from_local_datetime(&repeated_time).single(), None);

    assert!(matches!(New_York.from_local_datetime(&skipped_time), LocalResult::None));
    let LocalResult::Ambiguous(earlier, later) = New_York.from_local_datetime(&repeated_time) else {
        panic!("expected two mappings for {repeated_time}");
    };
    assert_eq!(earlier.naive_local(), repeated_time);
    assert_eq!(later.naive_local(), repeated_time);
    assert_eq!(earlier.with_timezone(&Utc).naive_utc(), civil(2026, 11, 1, 5, 30));
    assert_eq!(later.with_timezone(&Utc).naive_utc(), civil(2026, 11, 1, 6, 30));

    let schedule_time = civil(2026, 10, 31, 9, 0);
    let first = New_York.from_local_datetime(&schedule_time).single().unwrap();
    let after_24_hours = first + TimeDelta::hours(24);
    let next_date = schedule_time.date().succ_opt().unwrap();
    let next_local_time = next_date.and_time(schedule_time.time());
    let next = New_York.from_local_datetime(&next_local_time).single().unwrap();

    assert_eq!(after_24_hours.hour(), 8);
    assert_eq!(next.naive_local(), civil(2026, 11, 1, 9, 0));
    assert_eq!(next.signed_duration_since(first), TimeDelta::hours(25));

    println!("tzdb={} gap=unmapped", chrono_tz::IANA_TZDB_VERSION);
    println!(
        "fold_utc=[{},{}]",
        earlier.with_timezone(&Utc).to_rfc3339(),
        later.with_timezone(&Utc).to_rfc3339(),
    );
    println!("elapsed_24h={} next_civil={}", after_24_hours.hour(), next.hour());
}
```

The two `.single()` calls both yield `None`. Retaining the full mapping exposes two candidates for the fall fold and keeps the spring gap unmapped. The fixed duration produces 08:00 the next day. Resolving the next local calendar date preserves 09:00, with 25 elapsed hours between occurrences. The fixture does not choose a product policy for an ambiguous or nonexistent scheduled time.

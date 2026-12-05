# Keep the original monthly anchor

Run in a scratch Cargo project. The schedule targets the anchor's day of month and clamps independently in shorter months. The old calculation uses the February date as the input for March. The corrected calculation keeps the anchor and uses a separate month index.

Save as `Cargo.toml`.

```toml
[package]
name = "chrono-monthly-date-example"
version = "0.1.0"
edition = "2021"

[dependencies]
chrono = { version = "=0.4.45", default-features = false, features = ["std"] }
```

Save as `src/main.rs`.

```rust
use chrono::{Months, NaiveDate};

fn date(year: i32, month: u32, day: u32) -> NaiveDate {
    NaiveDate::from_ymd_opt(year, month, day).unwrap()
}

fn occurrences(anchor: NaiveDate, count: u32) -> Option<Vec<NaiveDate>> {
    (0..count)
        .map(|index| anchor.checked_add_months(Months::new(index)))
        .collect()
}

fn main() {
    let leap_anchor = date(2024, 1, 31);
    let chained_february = leap_anchor.checked_add_months(Months::new(1)).unwrap();
    let chained_march = chained_february.checked_add_months(Months::new(1)).unwrap();
    assert_eq!(chained_february, date(2024, 2, 29));
    assert_eq!(chained_march, date(2024, 3, 29));

    assert_eq!(
        occurrences(leap_anchor, 4).unwrap(),
        [
            date(2024, 1, 31),
            date(2024, 2, 29),
            date(2024, 3, 31),
            date(2024, 4, 30),
        ]
    );

    assert_eq!(
        occurrences(date(2023, 1, 31), 3).unwrap(),
        [date(2023, 1, 31), date(2023, 2, 28), date(2023, 3, 31)]
    );

    assert_eq!(
        occurrences(date(2024, 4, 30), 2).unwrap(),
        [date(2024, 4, 30), date(2024, 5, 30)]
    );
    assert!(occurrences(leap_anchor, 0).unwrap().is_empty());
    assert!(occurrences(NaiveDate::MAX, 2).is_none());
    println!("Offsets from the original date restored March 31 and handled the range limit");
}
```

Run `cargo run`. The chained version produces March 29 after leap-year February. Computing each offset from January 31 gives March 31 in both examples. An April 30 anchor yields May 30 under this fixed-day policy. The range test propagates an unsupported occurrence as `None`.

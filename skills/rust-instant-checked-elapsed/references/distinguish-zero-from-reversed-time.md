# Distinguish zero from reversed Rust elapsed time

Use an empty scratch directory. Each case uses a base instant and fixed offsets, so test results do not rely on sleeping or measuring scheduler delays. The latency recorder accepts a real zero but reports a reversed pair separately.

Save as `main.rs`.

```rust
use std::time::{Duration, Instant};

#[derive(Default)]
struct Measurements {
    samples: Vec<Duration>,
    invalid: usize,
}

impl Measurements {
    fn record(&mut self, start: Instant, finish: Instant) {
        match finish.checked_duration_since(start) {
            Some(elapsed) => self.samples.push(elapsed),
            None => self.invalid += 1,
        }
    }
}

#[test]
fn reversed_and_equal_have_distinct_outcomes() {
    let base = Instant::now();
    let offset = Duration::from_millis(25);
    let later = base.checked_add(offset).unwrap();
    assert_eq!(base.duration_since(later), Duration::ZERO);
    assert_eq!(base.duration_since(base), Duration::ZERO);

    let mut metrics = Measurements::default();
    metrics.record(base, later);
    metrics.record(base, base);
    metrics.record(later, base);
    assert_eq!(metrics.samples, [offset, Duration::ZERO]);
    assert_eq!(metrics.invalid, 1);
}

#[test]
fn expired_deadline_has_no_time_remaining() {
    let base = Instant::now();
    let offset = Duration::from_millis(25);
    let deadline = base.checked_add(offset).unwrap();
    let after = deadline.checked_add(offset).unwrap();

    assert_eq!(deadline.saturating_duration_since(base), offset);
    assert_eq!(deadline.saturating_duration_since(deadline), Duration::ZERO);
    assert_eq!(deadline.saturating_duration_since(after), Duration::ZERO);
}
```

Run from Windows PowerShell.

```powershell
rustc --edition 2021 --test main.rs -o checked-elapsed-tests.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\checked-elapsed-tests.exe
```

Both tests should pass. Using `duration_since` alone yields zero for both equal and reversed instants. The checked recorder stores the positive and real zero samples and counts one invalid pair. The deadline test independently verifies a positive remaining duration and zero at or after its deadline.

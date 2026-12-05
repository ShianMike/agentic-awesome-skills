# Sort Rust readings with an explicit NaN policy

Use a scratch directory. The same input is sorted under two policies. The first uses the floating-point total order. The second treats NaNs as missing and keeps them at the end in arrival order. Its signed zeros compare equal, so the stable sort retains their order as well.

Save as `main.rs`.

```rust
use std::cmp::Ordering;

const POSITIVE_NAN: f64 = f64::from_bits(0x7ff8_0000_0000_0001);
const NEGATIVE_NAN: f64 = f64::from_bits(0xfff8_0000_0000_0001);

#[derive(Clone, Copy)]
struct Reading {
    label: &'static str,
    value: f64,
}

fn readings() -> [Reading; 8] {
    [
        ("high", 4.0),
        ("missing-positive", POSITIVE_NAN),
        ("positive-zero", 0.0),
        ("negative-inf", f64::NEG_INFINITY),
        ("low", -3.0),
        ("negative-zero", -0.0),
        ("missing-negative", NEGATIVE_NAN),
        ("positive-inf", f64::INFINITY),
    ]
    .map(|(label, value)| Reading { label, value })
}

fn labels(rows: &[Reading]) -> Vec<&'static str> {
    rows.iter().map(|row| row.label).collect()
}

fn display_order(left: &Reading, right: &Reading) -> Ordering {
    match (left.value.is_nan(), right.value.is_nan()) {
        (true, true) => Ordering::Equal,
        (true, false) => Ordering::Greater,
        (false, true) => Ordering::Less,
        (false, false) if left.value == right.value => Ordering::Equal,
        (false, false) => left.value.total_cmp(&right.value),
    }
}

fn main() {
    assert_eq!(POSITIVE_NAN.partial_cmp(&1.0), None);
    assert_eq!(NEGATIVE_NAN.partial_cmp(&1.0), None);

    let mut ieee = readings();
    ieee.sort_by(|left, right| left.value.total_cmp(&right.value));
    assert_eq!(
        labels(&ieee),
        [
            "missing-negative",
            "negative-inf",
            "low",
            "negative-zero",
            "positive-zero",
            "high",
            "positive-inf",
            "missing-positive",
        ]
    );

    let mut display = readings();
    display.sort_by(display_order);
    assert_eq!(
        labels(&display),
        [
            "negative-inf",
            "low",
            "positive-zero",
            "negative-zero",
            "high",
            "positive-inf",
            "missing-positive",
            "missing-negative",
        ]
    );
    assert_eq!(display[2].value.to_bits(), 0.0_f64.to_bits());
    assert_eq!(display[3].value.to_bits(), (-0.0_f64).to_bits());
    println!("Both exact orders passed, and the display retained both signed zeros");
}
```

Run from Windows PowerShell.

```powershell
rustc --edition 2021 main.rs -o float-order-example.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\float-order-example.exe
```

The IEEE ordering puts the negative NaN first and the positive NaN last. The report ordering puts both missing readings last and their order matches the input. The exact bit checks verify both signs of zero survive. To reproduce the original failure, replace the IEEE comparator with `left.value.partial_cmp(&right.value).unwrap()` and rerun. The first NaN comparison panics.

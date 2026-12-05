# Exercise a feature-gated Cargo doctest

Run in a scratch Cargo library. The `report-format` feature exposes an API that promises at least two decimal digits. The unit test covers a code with two digits. The public doctest covers a one-digit code.

Save as `Cargo.toml`.

```toml
[package]
name = "doctest-feature-example"
version = "0.1.0"
edition = "2021"

[features]
default = []
report-format = []
```

Save as `src/lib.rs`.

```rust
/// Renders the report code with at least two decimal digits.
///
/// ```
/// use doctest_feature_example::report_code;
///
/// assert_eq!(report_code(7), "07");
/// ```
#[cfg(feature = "report-format")]
pub fn report_code(code: u8) -> String {
    format!("{code:02}")
}

#[cfg(all(test, feature = "report-format"))]
mod tests {
    use super::report_code;

    #[test]
    fn formats_a_two_digit_code() {
        assert_eq!(report_code(42), "42");
    }
}
```

Run from Windows PowerShell.

```powershell
cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
cargo test --locked --offline --no-default-features
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
cargo test --locked --offline --no-default-features --features report-format --all-targets
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
cargo test --locked --offline --no-default-features --features report-format --doc
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
```

In the corrected fixture, the feature-disabled run has zero applicable examples. The all-targets run with the feature passes one unit test. The feature-selected documentation run passes the `report_code` example.

To reproduce the missed failure, change the body of `report_code` to `code.to_string()` and rerun the same commands. The first two still pass. The documentation test runs and observes `"7"` where the public example expects `"07"`. Restore the formatting expression and rerun to verify the fix.

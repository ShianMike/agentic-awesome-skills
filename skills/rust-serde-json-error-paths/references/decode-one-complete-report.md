# Decode one complete JSON report with a field path

Use a scratch Cargo project. The fixture decodes a report with a bounded integer field on each job. It verifies a nested field error and then checks that a path-aware decoder still enforces a single JSON document.

Save as `Cargo.toml`.

```toml
[package]
name = "serde-json-error-paths-example"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "=1.0.229", features = ["derive"] }
serde_json = "=1.0.154"
serde_path_to_error = "=0.1.20"
```

Save as `src/main.rs`.

```rust
use serde::Deserialize;
use serde_path_to_error::Segment;

#[derive(Debug, Deserialize, PartialEq, Eq)]
struct Report {
    jobs: Vec<Job>,
}

#[derive(Debug, Deserialize, PartialEq, Eq)]
struct Job {
    retries: u8,
}

const EXTRA: &str = r#"{"jobs":[{"retries":2}]} {"jobs":[]}"#;

#[derive(Debug)]
enum DecodeError {
    Value(serde_path_to_error::Error<serde_json::Error>),
    Trailing(serde_json::Error),
}

fn decode_one(input: &str) -> Result<Report, DecodeError> {
    let mut decoder = serde_json::Deserializer::from_str(input);
    let report = serde_path_to_error::deserialize(&mut decoder).map_err(DecodeError::Value)?;
    decoder.end().map_err(DecodeError::Trailing)?;
    Ok(report)
}

fn main() {
    let invalid = r#"{"jobs":[{"retries":2},{"retries":"three"}]}"#;
    let Err(DecodeError::Value(error)) = decode_one(invalid) else {
        panic!("expected a nested value error");
    };
    let path: Vec<_> = error.path().iter().collect();
    assert!(matches!(
        path.as_slice(),
        [Segment::Map { key: outer }, Segment::Seq { index: 1 }, Segment::Map { key: field }]
            if outer == "jobs" && field == "retries"
    ));
    assert_eq!(error.path().to_string(), "jobs[1].retries");
    assert!(error.inner().is_data());

    let mut wrapped_only = serde_json::Deserializer::from_str(EXTRA);
    let first: Report = serde_path_to_error::deserialize(&mut wrapped_only).unwrap();
    assert_eq!(first.jobs, [Job { retries: 2 }]);

    let Err(DecodeError::Trailing(error)) = decode_one(EXTRA) else {
        panic!("expected rejection after the first report");
    };
    assert!(error.is_syntax());
    assert_eq!(error.column(), EXTRA.find(" {").unwrap() + 2);
    assert_eq!(
        decode_one("{\"jobs\":[{\"retries\":2}]} \r\n\t").unwrap(),
        first
    );
    println!("The nested path identified jobs[1].retries and the end check rejected trailing JSON");
}
```

Run `cargo run`. The data error identifies `jobs[1].retries`. With the wrapper alone, the first of two consecutive JSON values parses successfully. The explicit end check reports a syntax error at the next value. The final valid example succeeds with trailing whitespace.

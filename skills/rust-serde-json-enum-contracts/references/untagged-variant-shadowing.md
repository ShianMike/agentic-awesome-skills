# Verify which Serde variant receives a JSON object

Save the two blocks as `Cargo.toml` and `src/main.rs` in a new scratch directory. With the dependencies available in the local Cargo cache, run `cargo generate-lockfile --offline` and `cargo run --locked --offline`. If needed, `cargo fetch` can populate the cache from the project's trusted registry.

The legacy enum accepts the object `{"id":7,"priority":3}` as `Status`. Its first variant validates `id` and discards the extra property. The tagged format requires the intended variant to be named in the input.

```toml
[package]
name = "serde-json-enum-check"
version = "0.1.0"
edition = "2024"

[dependencies]
serde = { version = "=1.0.229", features = ["derive"] }
serde_json = "=1.0.154"
```

```rust
use serde::{Deserialize, Serialize};
use serde_json::{error::Category, json};

#[derive(Debug, Deserialize, Serialize, PartialEq, Eq)]
#[serde(untagged)]
enum LegacyEvent {
    Status { id: u32 },
    Dispatch { id: u32, priority: u8 },
}

#[derive(Debug, Deserialize, Serialize, PartialEq, Eq)]
#[serde(tag = "kind", rename_all = "snake_case", deny_unknown_fields)]
enum Event {
    Status { id: u32 },
    Dispatch { id: u32, priority: u8 },
}

fn main() -> Result<(), serde_json::Error> {
    let old_payload = r#"{"id":7,"priority":3}"#;
    let legacy: LegacyEvent = serde_json::from_str(old_payload)?;
    assert_eq!(legacy, LegacyEvent::Status { id: 7 });
    assert_eq!(serde_json::to_value(legacy)?, json!({"id": 7}));

    let payload = r#"{"kind":"dispatch","id":7,"priority":3}"#;
    let dispatch: Event = serde_json::from_str(payload)?;
    assert_eq!(dispatch, Event::Dispatch { id: 7, priority: 3 });
    assert_eq!(
        serde_json::to_value(dispatch)?,
        json!({"kind": "dispatch", "id": 7, "priority": 3}),
    );
    let status: Event = serde_json::from_str(r#"{"kind":"status","id":7}"#)?;
    assert_eq!(status, Event::Status { id: 7 });

    let rejected = [
        ("missing tag", old_payload),
        ("unknown tag", r#"{"kind":"future","id":7}"#),
        ("foreign field", r#"{"kind":"status","id":7,"priority":3}"#),
        ("missing field", r#"{"kind":"dispatch","id":7}"#),
        ("wrong type", r#"{"kind":"dispatch","id":7,"priority":"3"}"#),
    ];
    for (case, input) in rejected {
        let error = serde_json::from_str::<Event>(input).expect_err(case);
        assert_eq!(error.classify(), Category::Data, "{case}");
    }
    println!("legacy=status with priority lost; tagged=dispatch with priority 3; rejects=5");
    Ok(())
}
```

The fixture compares Rust variants and parsed JSON values, then requires a structured data error for each invalid case. It checks JSON only and does not treat strict rejection of additive fields as a universal compatibility requirement.

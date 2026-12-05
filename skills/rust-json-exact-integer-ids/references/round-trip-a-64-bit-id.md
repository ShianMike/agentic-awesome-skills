# Round-trip a Rust 64-bit ID through JavaScript

Use a scratch Cargo project with Node on the command path. The Node program parses ordinary JSON and writes it back to stdout. It receives only the synthetic test data. Rust checks both a numeric payload and records with decimal-string IDs.

Save as `Cargo.toml`.

```toml
[package]
name = "exact-json-integer-id-example"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "=1.0.229", features = ["derive"] }
serde_json = "=1.0.154"
```

Save as `consumer.mjs` in the Cargo project root.

```javascript
import { readFileSync } from "node:fs";

const record = JSON.parse(readFileSync(0, "utf8"));
process.stdout.write(JSON.stringify(record));
```

Save as `src/main.rs`.

```rust
use serde::{Deserialize, Serialize};

use std::{
    error::Error,
    io::Write,
    process::{Command, Stdio},
};

const UNSAFE_ID: u64 = 9_007_199_254_740_993;

fn through_node(input: &str) -> Result<Vec<u8>, Box<dyn Error>> {
    let mut child = Command::new("node")
        .arg("consumer.mjs")
        .stdin(Stdio::piped())
        .stdout(Stdio::piped())
        .stderr(Stdio::piped())
        .spawn()?;
    child.stdin.take().unwrap().write_all(input.as_bytes())?;
    let output = child.wait_with_output()?;
    if !output.status.success() {
        return Err(String::from_utf8_lossy(&output.stderr).into_owned().into());
    }
    Ok(output.stdout)
}

#[derive(Debug, PartialEq, Eq, Serialize, Deserialize)]
struct Record {
    #[serde(with = "decimal_id")]
    id: u64,
}

mod decimal_id {
    use serde::{de::Error as _, Deserialize, Deserializer, Serializer};

    pub fn serialize<S: Serializer>(id: &u64, serializer: S) -> Result<S::Ok, S::Error> {
        serializer.collect_str(id)
    }

    pub fn deserialize<'de, D: Deserializer<'de>>(deserializer: D) -> Result<u64, D::Error> {
        let raw = String::deserialize(deserializer)?;
        let id = raw.parse::<u64>().map_err(D::Error::custom)?;
        if id.to_string() != raw {
            return Err(D::Error::custom("expected a canonical decimal ID"));
        }
        Ok(id)
    }
}

fn main() -> Result<(), Box<dyn Error>> {
    const SAFE_ID: u64 = 9_007_199_254_740_991;
    let numeric = serde_json::to_string(&[SAFE_ID, UNSAFE_ID])?;
    assert_eq!(
        serde_json::from_str::<Vec<u64>>(&numeric)?,
        [SAFE_ID, UNSAFE_ID]
    );

    let returned: Vec<u64> = serde_json::from_slice(&through_node(&numeric)?)?;
    assert_eq!(returned, [SAFE_ID, 9_007_199_254_740_992]);

    let expected: Vec<_> = [0, SAFE_ID, UNSAFE_ID, u64::MAX]
        .into_iter()
        .map(|id| Record { id })
        .collect();
    let wire = serde_json::to_string(&expected)?;
    let bytes = through_node(&wire)?;
    let shape: serde_json::Value = serde_json::from_slice(&bytes)?;
    assert_eq!(shape[2]["id"].as_str(), Some("9007199254740993"));
    assert_eq!(shape[3]["id"].as_str(), Some("18446744073709551615"));
    assert_eq!(serde_json::from_slice::<Vec<Record>>(&bytes)?, expected);

    for invalid in [
        r#"{"id":42}"#,
        r#"{"id":"01"}"#,
        r#"{"id":"-1"}"#,
        r#"{"id":"18446744073709551616"}"#,
    ] {
        assert!(serde_json::from_str::<Record>(invalid).is_err());
    }
    println!("Node rounded one numeric ID and the decimal-string IDs round-tripped exactly");
    Ok(())
}
```

Run `cargo run` from the scratch directory. The original numeric value `9007199254740993` returns as `9007199254740992`, while `9007199254740991` survives. All four string IDs round-trip, including `u64::MAX`. The Rust wire field rejects numeric tokens, leading zeros, negative strings, and values above the supported range.

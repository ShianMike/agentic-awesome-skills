# Compare bytes with reordered keys

Two input documents contain the same object members. Their key order differs at the top level, in a nested object, and in an object inside an array. With `preserve_order`, the original serialization produces different bytes.

Sorting only the top-level map leaves the nested difference. Recursive normalization makes both byte sequences identical and leaves the original values available in their input order. Reversing the array still causes different normalized bytes.

Create a scratch directory with a `src` subdirectory. Save these blocks as `Cargo.toml` and `src/main.rs`.

```toml
[package]
name = "serde-json-object-order-example"
version = "0.1.0"
edition = "2021"

[dependencies]
serde_json = { version = "=1.0.154", features = ["preserve_order"] }
```

```rust
use serde_json::Value;

const SOURCE_A: &str = r#"{"z":3,"nested":{"b":2,"a":1},"a":[{"y":2,"x":1},0]}"#;
const SOURCE_B: &str = r#"{"a":[{"x":1,"y":2},0],"nested":{"a":1,"b":2},"z":3}"#;

fn normalized(value: &Value) -> serde_json::Result<Vec<u8>> {
    let mut copy = value.clone();
    copy.sort_all_objects();
    serde_json::to_vec(&copy)
}

fn main() -> serde_json::Result<()> {
    let a: Value = serde_json::from_str(SOURCE_A)?;
    let b: Value = serde_json::from_str(SOURCE_B)?;
    assert_eq!(a, b);
    assert_ne!(serde_json::to_vec(&a)?, serde_json::to_vec(&b)?);

    let mut root_only = a.clone();
    root_only.as_object_mut().unwrap().sort_keys();
    assert_ne!(serde_json::to_vec(&root_only)?, normalized(&b)?);

    let clean = normalized(&a)?;
    assert_eq!(clean, normalized(&b)?);
    assert_eq!(clean, SOURCE_B.as_bytes());
    assert_eq!(serde_json::to_vec(&a)?, SOURCE_A.as_bytes());

    let mut reordered_array = a.clone();
    reordered_array["a"].as_array_mut().unwrap().reverse();
    let bytes = normalized(&reordered_array)?;
    assert_ne!(bytes, clean);
    let decoded: Value = serde_json::from_slice(&bytes)?;
    assert_eq!(decoded, reordered_array);

    println!("equal objects now produce identical bytes and array order remains distinct");
    Ok(())
}
```

Run the following from the scratch directory. Omit `--offline` if the pinned crate and dependencies need to be fetched.

```text
cargo generate-lockfile --offline
cargo run --locked --offline
```

The assertions verify the exact compact JSON bytes and the semantic contents of a changed array after parsing the normalized output.

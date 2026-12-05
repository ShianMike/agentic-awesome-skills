# Order IDs across clock samples

A producer generates four UUIDv7 identifiers. The first two clock samples share one millisecond, the third moves backward by one millisecond, and the fourth moves forward. The sample ran on Windows with Rust 1.99.1 and uuid 1.29.3.

## Create a scratch crate

Save the manifest as `Cargo.toml`.

```toml
[package]
name = "uuid-v7-generation-order-example"
version = "0.1.0"
edition = "2021"

[dependencies]
uuid = { version = "=1.29.3", features = ["v7"] }
```

Save the Rust block as `src/main.rs`.

```rust
use uuid::{Builder, Uuid};

fn encoded_millis(id: Uuid) -> u64 {
    let (seconds, nanos) = id.get_timestamp().expect("v7 timestamp").to_unix();
    seconds * 1_000 + u64::from(nanos) / 1_000_000
}

fn main() {
    let start = 1_700_000_000_123;
    let samples = [start, start, start - 1, start + 1];
    let fixture_bytes = [[0xe0; 10], [0x10; 10], [0x90; 10], [0x30; 10]];

    // The fixed byte patterns model two independent entropy draws deterministically.
    let independent: [Uuid; 4] = std::array::from_fn(|index| {
        Builder::from_unix_timestamp_millis(samples[index], &fixture_bytes[index]).into_uuid()
    });
    assert_eq!(independent.map(encoded_millis), samples);
    assert!(independent[0] > independent[1]);
    assert!(independent[1] > independent[2]);

    let ordered = {
        let context = uuid::timestamp::context::ContextV7::new();
        samples.map(|sample_ms| {
            let seconds = sample_ms / 1_000;
            let nanos = (sample_ms % 1_000) as u32 * 1_000_000;
            Uuid::new_v7(uuid::Timestamp::from_unix(&context, seconds, nanos))
        })
    };
    let prefixes = ordered.map(encoded_millis);
    let same_millisecond_order = ordered[0] < ordered[1];
    let rollback_order = ordered[1] < ordered[2];
    println!(
        "raw_pair_reversed=true same_millisecond_order={same_millisecond_order} rollback_order={rollback_order}"
    );
    println!("encoded_milliseconds={prefixes:?}");

    assert!(
        same_millisecond_order,
        "the second UUID must sort after the first"
    );
    assert!(rollback_order, "the third UUID must sort after the second");
    assert!(ordered[2] < ordered[3]);
    assert_eq!(prefixes, [start, start, start, start + 1]);
    assert!(ordered.iter().all(|id| id.get_version_num() == 7));
}
```

## Reproduce the ordering failure

In a scratch copy, select the independent UUIDs as the generator output.

```diff
-    let ordered = {
-        let context = uuid::timestamp::context::ContextV7::new();
-        samples.map(|sample_ms| {
-            let seconds = sample_ms / 1_000;
-            let nanos = (sample_ms % 1_000) as u32 * 1_000_000;
-            Uuid::new_v7(uuid::Timestamp::from_unix(&context, seconds, nanos))
-        })
-    };
+    let ordered = independent;
```

Run both commands from the crate directory.

```powershell
cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
cargo run --locked --offline
```

The pinned dependencies must already be in Cargo's local cache. Populate it from the configured registry first if needed.

Both order comparisons returned false. The first two UUIDs shared the same encoded millisecond, and the fixed entropy patterns made the second sort before the first. The backward clock also made the third sort before the second. The first ordering assertion failed with exit code 101.

## Verify order with one retained context

Restore the complete Rust block and rerun `cargo run --locked --offline`. All assertions passed.

```text
raw_pair_reversed=true same_millisecond_order=true rollback_order=true
encoded_milliseconds=[1700000000123, 1700000000123, 1700000000123, 1700000000124]
```

The context kept the previous encoded millisecond for the backward observation, and the UUIDs remained in strict assignment order. The fixture does not test high counter pressure, concurrency, separate processes, or database comparison.

# Borrow plain and own escaped strings

Two JSON documents arrive as byte buffers. One contains the plain message `ready`. The other contains a newline escape that must be decoded. This example ran on Windows with Rust 1.99.1, Serde 1.0.229, and serde_json 1.0.154.

## Create a scratch crate

Save the manifest as `Cargo.toml`.

```toml
[package]
name = "serde-cow-strings-example"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "=1.0.229", features = ["derive"] }
serde_json = "=1.0.154"
```

Save the program as `src/main.rs`.

```rust
use serde::Deserialize;
use std::borrow::Cow;

#[derive(Deserialize)]
struct Record<'a> {
    #[serde(borrow)]
    message: Cow<'a, str>,
}

fn main() -> Result<(), serde_json::Error> {
    let plain = br#"{"message":"ready"}"#.to_vec();
    let escaped = br#"{"message":"line\nnext"}"#.to_vec();
    let ready: Record<'_> = serde_json::from_slice(&plain)?;
    let decoded: Record<'_> = serde_json::from_slice(&escaped)?;

    let ready_borrowed = matches!(&ready.message, Cow::Borrowed("ready"));
    let decoded_owned = matches!(&decoded.message, Cow::Owned(message) if message == "line\nnext");
    println!("plain_borrowed={ready_borrowed} escaped_owned={decoded_owned}");
    assert_eq!(ready.message, "ready");
    assert_eq!(decoded.message, "line\nnext");

    #[derive(Deserialize)]
    struct BorrowedOnly<'a> {
        message: &'a str,
    }

    let borrowed: BorrowedOnly<'_> = serde_json::from_slice(&plain)?;
    assert_eq!(borrowed.message, "ready");
    let failure = serde_json::from_slice::<BorrowedOnly<'_>>(&escaped);
    assert!(matches!(
        failure,
        Err(error) if error.classify() == serde_json::error::Category::Data
    ));

    assert!(decoded_owned, "the escaped string requires an owned value");
    assert!(
        ready_borrowed,
        "the plain string should borrow from the buffer"
    );
    Ok(())
}
```

## Reproduce a plain string being owned

In a scratch copy, remove the opt-in attribute on `Record::message`.

```diff
-    #[serde(borrow)]
     message: Cow<'a, str>,
```

Run from the scratch crate directory.

```powershell
cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
cargo run --locked --offline
```

The pinned libraries must be present in Cargo's local cache. Populate it from the configured registry first if needed.

The default field reported `plain_borrowed=false escaped_owned=true`. The decoded text assertions passed, then the plain-string ownership assertion failed with exit code 101.

## Verify both representations

Restore the complete Rust block and rerun `cargo run --locked --offline`. The program reported `plain_borrowed=true escaped_owned=true` and exited successfully. A borrowed-only `&str` field accepted the plain input and returned a data error for the escaped input.

The example verifies representation and correctness for those two inputs. It does not measure allocations across the parser, run against a streaming reader, or keep parsed values beyond the lifetime of their buffers.

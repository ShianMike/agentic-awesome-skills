# Retry after an initializer error

The simulated configuration loader returns `WouldBlock` once, then reads `active config` on its next attempt. The assertions share one cell. Tested on Windows with stable Rust 1.99.1 and `once_cell` 1.21.4.

## Create a scratch crate

Save this manifest as `Cargo.toml`.

```toml
[package]
name = "oncecell-retry-example"
version = "0.1.0"
edition = "2021"

[dependencies]
once_cell = "=1.21.4"
```

Save this program as `src/main.rs`.

```rust
use once_cell::sync::OnceCell;
use std::cell::Cell;
use std::io::ErrorKind;

fn main() {
    let attempts = Cell::new(0);
    let load_config = || {
        let attempt = attempts.get() + 1;
        attempts.set(attempt);
        match attempt {
            1 => Err(ErrorKind::WouldBlock),
            2 => Ok(String::from("active config")),
            _ => panic!("the cached success should skip this load"),
        }
    };

    let config = OnceCell::<String>::new();
    let read = || config.get_or_try_init(load_config).map(String::as_str);

    let first = read();
    let empty_after_error = config.get().is_none();
    let second = read();
    let third = read();
    println!(
        "first={first:?} empty_after_error={empty_after_error} second={second:?} third={third:?} attempts={}",
        attempts.get()
    );

    assert_eq!(first, Err(ErrorKind::WouldBlock));
    assert_eq!(second, Ok("active config"));
    assert!(empty_after_error);
    assert_eq!(third, Ok("active config"));
    assert_eq!(attempts.get(), 2);
}
```

## Reproduce the cached error

In a scratch copy, replace the cell and getter with the following variant.

```diff
-    let config = OnceCell::<String>::new();
-    let read = || config.get_or_try_init(load_config).map(String::as_str);
+    let config = OnceCell::<Result<String, ErrorKind>>::new();
+    let read = || {
+        config
+            .get_or_init(load_config)
+            .as_ref()
+            .map(String::as_str)
+            .map_err(|error| *error)
+    };
```

Run these commands from the crate directory.

```powershell
cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
cargo run --locked --offline
```

These commands require the pinned package in Cargo's local cache. Populate the cache from the configured registry first if needed.

The cached-result variant printed the following line and exited with code 101 when the second call returned the first error.

```text
first=Err(WouldBlock) empty_after_error=false second=Err(WouldBlock) third=Err(WouldBlock) attempts=1
```

## Verify the retry and the cached success

Restore the complete Rust block and rerun `cargo run --locked --offline`. The assertions passed and the program printed the following line.

```text
first=Err(WouldBlock) empty_after_error=true second=Ok("active config") third=Ok("active config") attempts=2
```

The first error left the cell empty, the second call loaded a value, and the third call reused it. This fixture controls attempt results directly and leaves I/O recovery, concurrent scheduling, and panic behavior outside the test.

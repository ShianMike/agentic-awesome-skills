# Test guard scope across Rust editions

Use an empty scratch directory. The fixture tries to read a cached value and seeds the lock on a miss. It uses `try_write` so a read held into the fallback produces a bounded result. Both implementations use the same writer operation and recheck the value under its guard.

Save as `main.rs`.

```rust
use std::sync::{RwLock, TryLockError};

#[derive(Debug, Eq, PartialEq)]
enum Lookup {
    Value(u32),
    WouldBlock,
}

fn seed_through_writer(slot: &RwLock<Option<u32>>) -> Lookup {
    match slot.try_write() {
        Ok(mut value) => Lookup::Value(*value.get_or_insert(7)),
        Err(TryLockError::WouldBlock) => Lookup::WouldBlock,
        Err(error) => panic!("fixture lock failed: {error}"),
    }
}

fn temporary_in_if_let(slot: &RwLock<Option<u32>>) -> Lookup {
    if let Some(value) = *slot.read().unwrap() {
        Lookup::Value(value)
    } else {
        seed_through_writer(slot)
    }
}

fn explicit_read_scope(slot: &RwLock<Option<u32>>) -> Lookup {
    let value = {
        let guard = slot.read().unwrap();
        *guard
    };

    if let Some(value) = value {
        Lookup::Value(value)
    } else {
        seed_through_writer(slot)
    }
}

fn main() {
    let edition = std::env::args().nth(1).expect("pass the compiled edition");
    let expected = match edition.as_str() {
        "2021" => Lookup::WouldBlock,
        "2024" => Lookup::Value(7),
        _ => panic!("use edition 2021 or 2024"),
    };

    let implicit = RwLock::new(None);
    let observed = temporary_in_if_let(&implicit);
    assert_eq!(observed, expected);

    let explicit = RwLock::new(None);
    assert_eq!(explicit_read_scope(&explicit), Lookup::Value(7));
    assert_eq!(*explicit.read().unwrap(), Some(7));

    let existing = RwLock::new(Some(19));
    assert_eq!(temporary_in_if_let(&existing), Lookup::Value(19));
    assert_eq!(explicit_read_scope(&existing), Lookup::Value(19));

    println!("Rust {edition}: implicit {observed:?}, explicit Value(7)");
}
```

Run from Windows PowerShell.

```powershell
rustc --edition 2021 main.rs -o if-let-guard-2021.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\if-let-guard-2021.exe '2021'
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
rustc --edition 2024 main.rs -o if-let-guard-2024.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\if-let-guard-2024.exe '2024'
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
```

With Rust 2021, the implicit read returns `WouldBlock` from the fallback. In Rust 2024 it inserts and returns `7`. The explicit scope inserts `7` under both editions. A prepopulated slot returns `19` in both versions. To reproduce the failed expectation on Rust 2021, run its executable with `2024` as the expected behavior.

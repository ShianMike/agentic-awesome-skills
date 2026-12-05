# Replace JSON in a reused buffer

Run this fixture in an empty Cargo project. It starts with a valid array, writes a shorter one over its prefix, and parses all bytes the consumer would get. It then tests two replacement strategies and forces serialization to fail after writing a prefix.

Save as `Cargo.toml`.

```toml
[package]
name = "json-buffer-reuse-example"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = "=1.0.229"
serde_json = "=1.0.154"
```

Save as `src/main.rs`.

```rust
use serde::{
    ser::{Error as _, SerializeSeq},
    Serialize, Serializer,
};
use std::io::Cursor;

const INITIAL: &[u8] = b"[123,456,789,1000]";

fn check_overwrite() -> serde_json::Result<()> {
    assert_eq!(
        serde_json::from_slice::<Vec<u32>>(INITIAL)?,
        [123, 456, 789, 1000]
    );
    let mut cursor = Cursor::new(INITIAL.to_vec());
    serde_json::to_writer(&mut cursor, &[7])?;

    let end = usize::try_from(cursor.position()).unwrap();
    let mut bytes = cursor.into_inner();
    assert_eq!(end, 3);
    assert_eq!(bytes.len(), INITIAL.len());
    assert_eq!(&bytes[..end], b"[7]");
    let trailing = serde_json::from_slice::<Vec<u32>>(&bytes).unwrap_err();
    assert!(trailing.is_syntax());
    assert_eq!(trailing.column(), end + 1);

    bytes.truncate(end);
    assert_eq!(bytes, b"[7]");
    assert_eq!(serde_json::from_slice::<Vec<u32>>(&bytes)?, [7]);
    Ok(())
}

struct FailsMidRecord;

impl Serialize for FailsMidRecord {
    fn serialize<S: Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error> {
        let mut sequence = serializer.serialize_seq(Some(2))?;
        sequence.serialize_element(&42)?;
        Err(S::Error::custom("fixture serialization stopped"))
    }
}

fn replace_json<T: Serialize + ?Sized>(
    published: &mut Vec<u8>,
    scratch: &mut Vec<u8>,
    payload: &T,
) -> serde_json::Result<()> {
    scratch.clear();
    serde_json::to_writer(&mut *scratch, payload)?;
    std::mem::swap(published, scratch);
    Ok(())
}

fn check_staging() -> serde_json::Result<()> {
    let mut published = INITIAL.to_vec();
    let mut scratch = Vec::new();
    let error = replace_json(&mut published, &mut scratch, &FailsMidRecord).unwrap_err();
    assert!(error.is_data());
    assert_eq!(scratch, b"[42");
    assert_eq!(published, INITIAL);

    replace_json(&mut published, &mut scratch, &[7])?;
    assert_eq!(published, b"[7]");
    assert_eq!(scratch, INITIAL);

    replace_json(&mut published, &mut scratch, &[8, 9])?;
    assert_eq!(published, b"[8,9]");
    assert_eq!(serde_json::from_slice::<Vec<u32>>(&published)?, [8, 9]);
    Ok(())
}

fn main() -> serde_json::Result<()> {
    check_overwrite()?;
    check_staging()?;
    println!("Truncation removed a stale tail and staging preserved the last valid JSON on error");
    Ok(())
}
```

Run `cargo run`. The initial overwrite advances to byte three and keeps the previous vector length. Parsing the entire vector reports a syntax error at column four. After truncation, the vector contains exactly `[7]`. The staging path preserves the published array after the fixture writes a partial prefix and fails. Two successful replacements prove the scratch buffer can be reused without publishing extra bytes.

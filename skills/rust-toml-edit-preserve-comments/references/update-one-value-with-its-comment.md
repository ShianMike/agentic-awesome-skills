# Update one value with its comment

A configuration sets `workers` to four with custom spacing and an inline comment. Direct assignment changes the number but drops decoration. The corrected update preserves the comment and exact text around the value and retains an unrelated table.

The fixture also updates a value inside an inline table. An unchanged numeric value keeps its original hexadecimal spelling.

Create a scratch directory with a `src` subdirectory. Save both blocks as `Cargo.toml` and `src/main.rs`.

```toml
[package]
name = "toml-edit-preserve-comments-example"
version = "0.1.0"
edition = "2021"

[dependencies]
toml_edit = "=0.25.21"
```

```rust
use toml_edit::{value, DocumentMut, Item, Value};

const INPUT: &str = "# runner defaults\n[runner]\nworkers  =  4 # keep an even count\nverbose = false\n\n[custom]\nlabel = 'keep this'\n";
const EXPECTED: &str = "# runner defaults\n[runner]\nworkers  =  8 # keep an even count\nverbose = false\n\n[custom]\nlabel = 'keep this'\n";

fn naive(input: &str) -> Result<String, toml_edit::TomlError> {
    let mut document: DocumentMut = input.parse()?;
    document["runner"]["workers"] = value(8);
    Ok(document.to_string())
}

#[derive(Debug, PartialEq, Eq)]
enum EditError {
    InvalidDocument,
    MissingValue,
    InvalidType,
}

fn update_workers(input: &str, workers: i64) -> Result<String, EditError> {
    let mut document: DocumentMut = input.parse().map_err(|_| EditError::InvalidDocument)?;
    let current = document
        .get_mut("runner")
        .and_then(Item::as_table_like_mut)
        .and_then(|table| table.get_mut("workers"))
        .ok_or(EditError::MissingValue)?
        .as_value_mut()
        .ok_or(EditError::InvalidType)?;

    let previous = current.as_integer().ok_or(EditError::InvalidType)?;
    if previous == workers {
        return Ok(input.to_owned());
    }

    let mut replacement = Value::from(workers);
    *replacement.decor_mut() = current.decor().clone();
    *current = replacement;
    Ok(document.to_string())
}

fn main() {
    let without_decor = naive(INPUT).unwrap();
    assert!(!without_decor.contains("# keep an even count"));
    assert_ne!(without_decor, EXPECTED);

    let edited = update_workers(INPUT, 8).unwrap();
    assert_eq!(edited, EXPECTED);
    let parsed: DocumentMut = edited.parse().unwrap();
    assert_eq!(parsed["runner"]["workers"].as_integer(), Some(8));
    assert_eq!(parsed["custom"]["label"].as_str(), Some("keep this"));

    let inline = "runner = { workers =  0x04, verbose = false } # custom\n";
    assert_eq!(update_workers(inline, 4).unwrap(), inline);
    let inline_edited = update_workers(inline, 8).unwrap();
    assert_eq!(
        inline_edited,
        "runner = { workers =  8, verbose = false } # custom\n"
    );

    assert_eq!(
        update_workers("[runner]\n", 8),
        Err(EditError::MissingValue)
    );
    assert_eq!(
        update_workers("[runner]\nworkers = '4'\n", 8),
        Err(EditError::InvalidType)
    );
    assert_eq!(
        update_workers("[runner\n", 8),
        Err(EditError::InvalidDocument)
    );

    println!("verified exact edits, unchanged input, and three rejected cases");
}
```

Run these commands from the scratch directory. Omit `--offline` if the pinned dependencies need to be fetched.

```text
cargo generate-lockfile --offline
cargo run --locked --offline
```

A successful run checks both exact outputs and reparses the changed document. It verifies that a missing key, a wrong-type value, and invalid TOML are reported before any file write.

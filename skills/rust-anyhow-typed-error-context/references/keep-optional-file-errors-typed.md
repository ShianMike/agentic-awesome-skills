# Keep optional-file errors typed

An optional settings file may fall back to defaults when it is absent. A permission failure must reach the caller. The fixture formats one I/O error as text and then observes that the existing classifier can no longer recognize it.

Adding typed Anyhow context preserves the original `io::Error`. A separate adapter example stores the I/O cause behind a standard `Error::source()` and recovers it through the chain.

Create a scratch directory with a `src` subdirectory. Save these blocks as `Cargo.toml` and `src/main.rs`.

```toml
[package]
name = "anyhow-typed-context-example"
version = "0.1.0"
edition = "2021"

[dependencies]
anyhow = "=1.0.105"
```

```rust
use anyhow::{Context, Error};
use std::{fmt, io};

#[derive(Debug)]
struct ReadingSettings;

impl fmt::Display for ReadingSettings {
    fn fmt(&self, output: &mut fmt::Formatter<'_>) -> fmt::Result {
        output.write_str("reading workspace settings")
    }
}

#[derive(Debug, PartialEq, Eq)]
enum Decision {
    UseDefaults,
    ReportFailure,
}

fn classify(error: &Error) -> Decision {
    match error.downcast_ref::<io::Error>().map(io::Error::kind) {
        Some(io::ErrorKind::NotFound) => Decision::UseDefaults,
        _ => Decision::ReportFailure,
    }
}

fn erased(error: io::Error) -> Error {
    Error::msg(error.to_string()).context(ReadingSettings)
}

fn contextual(error: io::Error) -> Error {
    Err::<(), _>(error).context(ReadingSettings).unwrap_err()
}

#[derive(Debug)]
struct AdapterFailure(io::Error);

impl fmt::Display for AdapterFailure {
    fn fmt(&self, output: &mut fmt::Formatter<'_>) -> fmt::Result {
        output.write_str("settings adapter failed")
    }
}

impl std::error::Error for AdapterFailure {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        Some(&self.0)
    }
}

fn main() {
    let stringified = erased(io::ErrorKind::NotFound.into());
    assert_eq!(classify(&stringified), Decision::ReportFailure);
    assert!(stringified.downcast_ref::<io::Error>().is_none());

    let missing = contextual(io::ErrorKind::NotFound.into());
    assert!(missing.downcast_ref::<ReadingSettings>().is_some());
    assert_eq!(classify(&missing), Decision::UseDefaults);

    let denied = contextual(io::ErrorKind::PermissionDenied.into());
    assert_eq!(classify(&denied), Decision::ReportFailure);
    assert_eq!(
        denied.downcast_ref::<io::Error>().map(io::Error::kind),
        Some(io::ErrorKind::PermissionDenied)
    );

    let wrapped =
        Error::new(AdapterFailure(io::ErrorKind::NotFound.into())).context(ReadingSettings);
    assert!(wrapped.downcast_ref::<AdapterFailure>().is_some());
    assert!(wrapped.downcast_ref::<io::Error>().is_none());
    let source_kind = wrapped
        .chain()
        .find_map(|cause| cause.downcast_ref::<io::Error>())
        .map(io::Error::kind);
    assert_eq!(source_kind, Some(io::ErrorKind::NotFound));

    println!("stringified=ReportFailure missing=UseDefaults denied=ReportFailure source=NotFound");
}
```

Run the following from the scratch directory. Omit `--offline` if the pinned package needs to be fetched.

```text
cargo generate-lockfile --offline
cargo run --locked --offline
```

The program asserts the exact decisions for a stringified missing error, a contextualized missing error, and a permission error. It also asserts that the typed adapter is directly available and its inner I/O error is present in the source chain.

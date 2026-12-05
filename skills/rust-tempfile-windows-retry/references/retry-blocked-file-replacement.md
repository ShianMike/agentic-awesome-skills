# Retry a blocked Windows replacement

A disposable file contains `old`. The fixture opens a read handle that allows read and write sharing and excludes delete sharing. A staged replacement contains `new`. The first `persist` fails while the handle is held.

The fixture checks both paths after that failure. The same staged file then replaces the destination after the handle closes. This reproduces Windows sharing behavior without a background process or a timed retry.

Create a scratch directory with a `src` subdirectory on Windows. Save the two blocks as `Cargo.toml` and `src/main.rs`.

```toml
[package]
name = "windows-persist-retry-example"
version = "0.1.0"
edition = "2021"

[dependencies]
tempfile = "=3.27.0"
```

```rust
use std::{
    fs::{self, File, OpenOptions},
    io::{self, Write},
    os::windows::fs::OpenOptionsExt,
    path::Path,
};
use tempfile::{tempdir_in, NamedTempFile};

const FILE_SHARE_READ: u32 = 0x1;
const FILE_SHARE_WRITE: u32 = 0x2;

fn hold_without_delete_sharing(path: &Path) -> io::Result<File> {
    OpenOptions::new()
        .read(true)
        .share_mode(FILE_SHARE_READ | FILE_SHARE_WRITE)
        .open(path)
}

fn stage(directory: &Path, bytes: &[u8]) -> io::Result<NamedTempFile> {
    let mut file = NamedTempFile::new_in(directory)?;
    file.write_all(bytes)?;
    file.as_file().sync_all()?;
    Ok(file)
}

fn main() -> io::Result<()> {
    let scratch = tempdir_in(".")?;
    let destination = scratch.path().join("state.txt");
    fs::write(&destination, b"old")?;

    let held = hold_without_delete_sharing(&destination)?;
    let staged = stage(scratch.path(), b"new")?;
    let staged_path = staged.path().to_path_buf();

    let failure = staged
        .persist(&destination)
        .expect_err("the held reader must block replacement");
    let error_code = failure.error.raw_os_error();
    assert_eq!(fs::read(&destination)?, b"old");
    assert_eq!(failure.file.path(), staged_path.as_path());
    assert_eq!(fs::read(failure.file.path())?, b"new");

    drop(held);
    let published = failure.file.persist(&destination)?;
    drop(published);
    assert_eq!(fs::read(&destination)?, b"new");
    assert!(!staged_path.try_exists()?);

    println!("first_error={error_code:?} old_preserved=true recovered_payload=3");
    Ok(())
}
```

Run the following from the scratch directory. Omit `--offline` if the pinned package and its dependencies need to be fetched.

```text
cargo generate-lockfile --offline
cargo run --locked --offline
```

The assertions check the old destination, the returned three-byte staged file, and the final three-byte destination. The program reports the raw OS error when Windows supplies one. The error may depend on the filesystem or replacement API. The fixture establishes the cause by comparing the same operation while the handle is held and after it closes.

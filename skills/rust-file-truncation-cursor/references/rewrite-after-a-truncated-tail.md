# Rewrite after a truncated tail

The fixture writes a seven-byte header and a ten-byte unfinished record. It trims the file back to the header and writes a six-byte replacement record. The test ran on Windows with Rust 1.99.1.

## Create a scratch fixture

Save the Rust block as `main.rs` in a scratch directory.

```rust
use std::fs::{self, OpenOptions};
use std::io::{self, Seek, Write};

fn main() -> io::Result<()> {
    let path = std::env::args_os().nth(1).ok_or_else(|| {
        io::Error::new(io::ErrorKind::InvalidInput, "pass a new scratch file path")
    })?;
    let mut file = OpenOptions::new()
        .write(true)
        .create_new(true)
        .open(&path)?;

    let header = b"HEADER\n";
    let unfinished = b"unfinished";
    let next = b"ready\n";
    file.write_all(header)?;
    file.write_all(unfinished)?;
    let old_end = file.stream_position()?;

    let valid_len = header.len() as u64;
    file.set_len(valid_len)?;
    let cursor_after_truncate = file.stream_position()?;
    assert_eq!(file.metadata()?.len(), valid_len);
    assert_eq!(cursor_after_truncate, old_end);

    file.seek(std::io::SeekFrom::Start(valid_len))?;
    let write_offset = file.stream_position()?;
    file.write_all(next)?;
    drop(file);

    let contents = fs::read(path)?;
    let zero_bytes = contents.iter().filter(|&&byte| byte == 0).count();
    println!(
        "cursor_after_truncate={cursor_after_truncate} write_offset={write_offset} length={} zero_bytes={zero_bytes}",
        contents.len()
    );
    assert_eq!(contents, [header.as_slice(), next.as_slice()].concat());
    Ok(())
}
```

## Reproduce the gap

In a scratch copy, omit the explicit seek before the replacement write.

```diff
-    file.seek(std::io::SeekFrom::Start(valid_len))?;
+    // Continue with the previous write cursor.
```

Run the PowerShell block in that directory.

```powershell
rustc --edition 2021 .\main.rs -o .\fixture.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
$scratchFile = Join-Path (Get-Location).Path ('rollback-' + [guid]::NewGuid().ToString('N') + '.bin')
& .\fixture.exe $scratchFile
```

The fixture reported `cursor_after_truncate=17 write_offset=17 length=23 zero_bytes=10`. The truncated file measured seven bytes before the rewrite, but the retained cursor put the next write ten bytes later. The reopened-byte assertion failed with exit code 101.

## Verify the new write position

Restore the complete Rust block, rebuild, and rerun the same PowerShell block. It creates a fresh path for each run.

```text
cursor_after_truncate=17 write_offset=7 length=13 zero_bytes=0
```

The reopened file contained exactly `HEADER\nready\n`. The fixture leaves the generated file in the scratch directory for inspection. It does not test concurrent handles, append mode, filesystem allocation, or power-loss recovery.

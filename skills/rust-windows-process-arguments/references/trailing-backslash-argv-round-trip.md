# Verify the arguments received by a Windows Rust child

Save the Rust block as `fixture.rs`. On Windows PowerShell, run `rustc +stable --edition 2024 fixture.rs -o fixture.exe` and then `.\fixture.exe`. No crates or shell commands are needed inside the fixture.

The four values include a synthetic path with a trailing backslash, an empty string, Unicode, and embedded quotes. The program starts a child mode of its own executable and distinguishes an exact argument match from a mismatch using the child's exit code.

```rust
use std::ffi::{OsStr, OsString};
use std::io;
use std::os::windows::process::CommandExt;
use std::process::{Command, ExitCode};

const INPUTS: [&str; 4] = [r"C:\Fixture Folder\output\", "", "café", r#"say "hello""#];

fn check_received() -> ExitCode {
    let actual: Vec<OsString> = std::env::args_os().skip(2).collect();
    let expected: Vec<OsString> = INPUTS.iter().map(OsString::from).collect();
    if actual == expected {
        return ExitCode::SUCCESS;
    }
    eprintln!("expected={expected:?}; actual={actual:?}");
    ExitCode::from(7)
}

fn main() -> io::Result<ExitCode> {
    if std::env::args_os().nth(1).as_deref() == Some(OsStr::new("--verify-child")) {
        return Ok(check_received());
    }

    let exe = std::env::current_exe()?;
    let naive = INPUTS.iter()
        .map(|arg| format!(r#""{arg}""#))
        .collect::<Vec<_>>()
        .join(" ");
    // Reproduce the legacy formatting bug with fixed data and our own child.
    let old = Command::new(&exe)
        .arg("--verify-child")
        .raw_arg(naive)
        .output()?;
    let fixed = Command::new(&exe)
        .arg("--verify-child")
        .args(INPUTS)
        .output()?;

    assert_eq!(old.status.code(), Some(7));
    assert_eq!(fixed.status.code(), Some(0), "{:?}", fixed.stderr);
    // Diagnostic only. All pass and fail decisions use the child's exact vector comparison.
    print!("{}", String::from_utf8_lossy(&old.stderr));
    println!(
        "manually_quoted={:?}, structured={:?}, expected_arguments={}",
        old.status.code(), fixed.status.code(), INPUTS.len(),
    );
    Ok(ExitCode::SUCCESS)
}
```

The manually quoted invocation merges and changes arguments. The structured invocation delivers all four values in order. The diagnostic displays only the fixed strings from the fixture.

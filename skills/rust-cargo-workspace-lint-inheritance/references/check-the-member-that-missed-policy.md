# Check the member that missed policy

The workspace declares `unused_must_use = "deny"`. Its service is selected by default, while a utility parses a port and discards the result. The example ran on Windows with Cargo and Rust 1.99.1 and uses no external crates.

## Create the scratch workspace

Save the root manifest as `Cargo.toml`.

```toml
[workspace]
members = ["service", "tool"]
default-members = ["service"]
resolver = "2"

[workspace.lints.rust]
unused_must_use = "deny"
```

Save this manifest as `service/Cargo.toml`.

```toml
[package]
name = "fixture-service"
version = "0.1.0"
edition = "2021"

[lints]
workspace = true
```

Save this code as `service/src/lib.rs`.

```rust
pub fn default_port() -> u16 {
    8080
}
```

Save this manifest as `tool/Cargo.toml`.

```toml
[package]
name = "fixture-tool"
version = "0.1.0"
edition = "2021"
```

Save the utility as `tool/src/lib.rs`.

```rust
pub fn configured_port(input: &str) -> Result<u16, std::num::ParseIntError> {
    input.parse::<u16>();
    Ok(8080)
}

#[cfg(test)]
mod tests {
    use super::configured_port;

    #[test]
    fn preserves_valid_input_and_rejects_invalid_input() {
        assert_eq!(configured_port("9090"), Ok(9090));
        assert!(configured_port("invalid").is_err());
        assert!(configured_port("65536").is_err());
    }
}
```

## Reproduce the unexpected pass

Run these commands from the workspace root. Capture each exit code immediately after the corresponding command to retain its result.

```powershell
cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
cargo check --locked --offline --message-format=json > 'default.jsonl'
$defaultExit = $LASTEXITCODE
cargo check --workspace --locked --offline --message-format=json > 'unopted.jsonl'
$unoptedExit = $LASTEXITCODE
[pscustomobject]@{DefaultExit=$defaultExit; UnoptedExit=$unoptedExit}
```

The root check exited 0 with only the service's compiler artifact. The workspace check included the utility and also exited 0. Its JSON diagnostic for `fixture_tool` recorded rustc's `unused_must_use` at warning level.

## Verify the lint reaches the member

Append this to `tool/Cargo.toml`.

```toml
[lints]
workspace = true
```

Rerun the workspace check while the original utility remains present.

```powershell
cargo check --workspace --locked --offline --message-format=json > 'inherited.jsonl'
$LASTEXITCODE
```

Cargo exited 101. The utility's `unused_must_use` diagnostic now had error severity.

## Fix the ignored result and verify

Replace `tool/src/lib.rs` with this version, keeping the member's lint inheritance in place.

```rust
pub fn configured_port(input: &str) -> Result<u16, std::num::ParseIntError> {
    input.parse::<u16>()
}

#[cfg(test)]
mod tests {
    use super::configured_port;

    #[test]
    fn preserves_valid_input_and_rejects_invalid_input() {
        assert_eq!(configured_port("9090"), Ok(9090));
        assert!(configured_port("invalid").is_err());
        assert!(configured_port("65536").is_err());
    }
}
```

Run this script from the workspace root.

```powershell
$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $false
function Find-ToolLint([string] $Path, [string] $Level) {
    @(Get-Content -LiteralPath $Path | ForEach-Object { $_ | ConvertFrom-Json } |
        Where-Object { $_.reason -eq 'compiler-message' -and
            $_.target.name -eq 'fixture_tool' -and $_.message.code.code -eq 'unused_must_use' -and
            $_.message.level -eq $Level }).Count
}
cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
cargo check --workspace --locked --offline --message-format=json > 'fixed.jsonl'
$checkCode = $LASTEXITCODE
if ($checkCode -ne 0) { exit $checkCode }
if ((Find-ToolLint 'fixed.jsonl' 'warning') -ne 0 -or (Find-ToolLint 'fixed.jsonl' 'error') -ne 0) {
    throw 'The tool still emitted unused_must_use'
}
'fixed workspace exit 0, tool lint diagnostics 0'
cargo test --workspace --locked --offline
exit $LASTEXITCODE
```

The workspace check passed with no utility diagnostic for the lint. The test preserved a valid configured port and correctly rejected malformed and out-of-range inputs. The fixture covers rustc library checks and one unit test. Clippy, external dependencies, and feature combinations are outside the example.

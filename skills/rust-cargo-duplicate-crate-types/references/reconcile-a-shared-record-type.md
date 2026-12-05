# Reconcile a shared record type

A producer returns `record_types::Record` from a local `1.0.0` crate. The consumer initially imports the same struct declaration from `2.0.0`. Cargo resolves both packages and Rust rejects passing the producer's value into the consumer's function.

Run this block in an empty scratch directory using PowerShell 7. It writes four local Cargo packages and uses no registry dependencies. The checks read the resolved package versions and compiler diagnostic codes. The corrected graph shares one type and runs the consumer.

```powershell
$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $false
$projectRoot = (Get-Location).Path
$existing = @('Cargo.toml', 'src', 'record-source', 'types-v1', 'types-v2' | Where-Object {
    Test-Path -LiteralPath (Join-Path $projectRoot $_)
})
if ($existing.Count -gt 0) { throw 'Use an empty scratch project directory.' }
function Write-Fixture($relative, $contents) {
    $path = Join-Path $projectRoot $relative
    [IO.Directory]::CreateDirectory((Split-Path -Parent $path)) | Out-Null
    [IO.File]::WriteAllText($path, $contents + [char]10)
}

Write-Fixture 'Cargo.toml' @'
[package]
name = "crate-identity-example"
version = "0.1.0"
edition = "2021"

[dependencies]
record-types = { path = "types-v2" }
record-source = { path = "record-source" }
'@

Write-Fixture 'src/main.rs' @'
fn value(record: record_types::Record) -> u8 {
    record.0
}

fn main() {
    let actual = value(record_source::load());
    assert_eq!(actual, 7);
    println!("record={actual}");
}
'@

Write-Fixture 'record-source/Cargo.toml' @'
[package]
name = "record-source"
version = "0.1.0"
edition = "2021"

[dependencies]
record-types = { path = "../types-v1" }
'@

Write-Fixture 'record-source/src/lib.rs' @'
pub fn load() -> record_types::Record {
    record_types::Record(7)
}
'@

Write-Fixture 'types-v1/Cargo.toml' @'
[package]
name = "record-types"
version = "1.0.0"
edition = "2021"
'@

Write-Fixture 'types-v2/Cargo.toml' @'
[package]
name = "record-types"
version = "2.0.0"
edition = "2021"
'@

$recordType = 'pub struct Record(pub u8);'
Write-Fixture 'types-v1/src/lib.rs' $recordType
Write-Fixture 'types-v2/src/lib.rs' $recordType

function Get-RecordVersions {
    $metadata = @(cargo metadata --format-version 1 --locked --offline)
    if ($LASTEXITCODE -ne 0) { throw 'Cargo metadata failed.' }
    $packages = ($metadata | ConvertFrom-Json).packages
    $packages | Where-Object name -eq 'record-types' | ForEach-Object version | Sort-Object
}

cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { throw 'Cargo lockfile generation failed.' }
$before = @(Get-RecordVersions)
if (($before -join ',') -cne '1.0.0,2.0.0') { throw 'Expected both record-types versions.' }
$messages = @(cargo check --locked --offline --message-format=json)
$checkExit = $LASTEXITCODE
$codes = @($messages | ConvertFrom-Json | Where-Object {
    $_.reason -eq 'compiler-message' -and $_.message.level -eq 'error'
} | ForEach-Object { $_.message.code.code } | Where-Object { $_ } | Sort-Object -Unique)
if ($checkExit -eq 0 -or 'E0308' -notin $codes) {
    throw 'The mismatched crate instances did not produce the expected type error.'
}
[pscustomobject]@{ Versions = $before; Exit = $checkExit; Codes = $codes } | ConvertTo-Json -Compress

cargo tree --locked --offline --duplicates
if ($LASTEXITCODE -ne 0) { throw 'Cargo could not show the duplicate edges.' }

$manifest = Join-Path $projectRoot 'Cargo.toml'
$updated = [IO.File]::ReadAllText($manifest).Replace('path = "types-v2"', 'path = "types-v1"')
[IO.File]::WriteAllText($manifest, $updated)
cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { throw 'Cargo lockfile regeneration failed.' }
$after = @(Get-RecordVersions)
if (($after -join ',') -cne '1.0.0') { throw 'Expected one shared record-types version.' }
[pscustomobject]@{ SharedVersions = $after } | ConvertTo-Json -Compress

cargo run --locked --offline
if ($LASTEXITCODE -ne 0) { throw 'The corrected consumer failed.' }
```

The first graph shows `1.0.0` and `2.0.0` and compilation fails with `E0308`. The final graph shows `1.0.0`, and the consumer prints `record=7` after checking the passed value.

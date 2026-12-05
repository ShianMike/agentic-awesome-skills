# Track generated inputs across warm builds

The Rust binary prints output from a template and data file, prefixed by a caller-supplied label. The worked example first registers only the template with Cargo. Changing the data file or the label leaves the printed output stale in a reused target directory. Registering both inputs makes each change visible without cleaning.

Create an empty scratch directory with a `src` subdirectory. Save these blocks as `Cargo.toml`, `build.rs`, and `src/main.rs` in that order.

```toml
[package]
name = "build-script-inputs-example"
version = "0.1.0"
edition = "2021"
```

```rust
use std::{env, fs, io, path::PathBuf};

fn main() -> io::Result<()> {
    println!("cargo:rerun-if-changed=inputs/template.txt");
    println!("cargo:rerun-if-changed=inputs/data.txt");
    println!("cargo:rerun-if-env-changed=AAS_CARGO_FIXTURE_LABEL");

    let template = fs::read_to_string("inputs/template.txt")?;
    let data = fs::read_to_string("inputs/data.txt")?;
    let label = env::var("AAS_CARGO_FIXTURE_LABEL").unwrap_or_else(|_| "default".to_owned());
    let rendered = template.trim().replace("{value}", data.trim());
    let output = format!("{label}|{rendered}\n");

    let out_dir = env::var_os("OUT_DIR")
        .map(PathBuf::from)
        .ok_or_else(|| io::Error::other("Cargo did not set OUT_DIR"))?;
    fs::write(out_dir.join("generated.txt"), output)
}
```

```rust
fn main() {
    let generated = include_str!(concat!(env!("OUT_DIR"), "/generated.txt"));
    print!("{generated}");
}
```

From the scratch directory, run the following block in PowerShell 7. It temporarily removes two rerun directives from the scratch script, checks the stale output, and restores the directives. It keeps the same `target/fixture` directory for all builds. The short pauses separate file modification times.

```powershell
$ErrorActionPreference = 'Stop'
$completeBuild = @(Get-Content -LiteralPath 'build.rs')
$omitted = @(
    '    println!("cargo:rerun-if-changed=inputs/data.txt");'
    '    println!("cargo:rerun-if-env-changed=AAS_CARGO_FIXTURE_LABEL");'
)
$incompleteBuild = @($completeBuild | Where-Object { $_ -cnotin $omitted })
if ($completeBuild.Count - $incompleteBuild.Count -ne $omitted.Count) {
    throw 'Save the full build.rs exactly as shown before running this example.'
}

function Assert-GeneratedOutput($step, $expected) {
    $actual = @(cargo run --quiet --locked --offline --target-dir 'target/fixture')
    if ($LASTEXITCODE -ne 0 -or $actual.Count -ne 1 -or $actual[0] -cne $expected) {
        throw "$step expected [$expected] and received [$($actual -join ', ')]"
    }
    "[$step] $($actual[0])"
}

New-Item -ItemType Directory -Path 'inputs' | Out-Null
Set-Content -LiteralPath 'inputs/template.txt' -Value 'value={value}' -Encoding ascii
Set-Content -LiteralPath 'inputs/data.txt' -Value 'one' -Encoding ascii
cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { throw 'Cargo lockfile generation failed.' }

$savedLabel = $env:AAS_CARGO_FIXTURE_LABEL
try {
    Set-Content -LiteralPath 'build.rs' -Value $incompleteBuild -Encoding ascii
    $env:AAS_CARGO_FIXTURE_LABEL = 'first'
    Assert-GeneratedOutput 'initial' 'first|value=one'

    Start-Sleep -Milliseconds 1100
    Set-Content -LiteralPath 'inputs/data.txt' -Value 'two' -Encoding ascii
    Assert-GeneratedOutput 'stale after file edit' 'first|value=one'

    $env:AAS_CARGO_FIXTURE_LABEL = 'second'
    Assert-GeneratedOutput 'stale after environment edit' 'first|value=one'

    Set-Content -LiteralPath 'build.rs' -Value $completeBuild -Encoding ascii
    Assert-GeneratedOutput 'registered both inputs' 'second|value=two'

    Start-Sleep -Milliseconds 1100
    Set-Content -LiteralPath 'inputs/data.txt' -Value 'three' -Encoding ascii
    Assert-GeneratedOutput 'tracked file edit' 'second|value=three'

    $env:AAS_CARGO_FIXTURE_LABEL = 'third'
    Assert-GeneratedOutput 'tracked environment edit' 'third|value=three'

    $env:AAS_CARGO_FIXTURE_LABEL = $null
    Assert-GeneratedOutput 'tracked environment removal' 'default|value=three'
}
finally {
    Set-Content -LiteralPath 'build.rs' -Value $completeBuild -Encoding ascii
    $env:AAS_CARGO_FIXTURE_LABEL = $savedLabel
}
```

The stale checks continue to print `first|value=one`. After restoring the watches, the binary prints the current `second|value=two`. Later changes produce `second|value=three`, `third|value=three`, and `default|value=three` in sequence. Each run checks its exact output and exit status.

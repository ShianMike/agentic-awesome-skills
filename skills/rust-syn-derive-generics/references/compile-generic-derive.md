# Compile a derive for generic types

A proc-macro crate implements `TypeLabel` for a plain type and for a `Frame` with a lifetime, a type parameter, a const parameter, and a `where` predicate. If the generated impl omits the generics, the consumer cannot compile its lifetime. If the impl forwards generic arguments without the predicate, its generic type fails the required bound.

Create a scratch directory with `src` and `label-derive/src` subdirectories. Save the first two blocks as `Cargo.toml` and `label-derive/Cargo.toml`. Save the Rust blocks as `label-derive/src/lib.rs` and `src/main.rs`.

```toml
[package]
name = "derive-generics-example"
version = "0.1.0"
edition = "2021"

[dependencies]
label-derive = { path = "label-derive" }
```

```toml
[package]
name = "label-derive"
version = "0.1.0"
edition = "2021"

[lib]
proc-macro = true

[dependencies]
quote = "=1.0.47"
syn = "=2.0.119"
```

```rust
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, DeriveInput};

#[proc_macro_derive(TypeLabel)]
pub fn derive_type_label(input: TokenStream) -> TokenStream {
    let DeriveInput {
        ident, generics, ..
    } = parse_macro_input!(input as DeriveInput);
    let (impl_generics, type_generics, where_clause) = generics.split_for_impl();

    quote! {
        impl #impl_generics TypeLabel for #ident #type_generics #where_clause {
            fn type_label(&self) -> &'static str {
                stringify!(#ident)
            }
        }
    }
    .into()
}
```

```rust
use label_derive::TypeLabel;

trait TypeLabel {
    fn type_label(&self) -> &'static str;
}

#[derive(TypeLabel)]
struct Marker;

#[derive(TypeLabel)]
struct Frame<'a, T = u8, const N: usize = 2>
where
    T: std::fmt::Debug,
{
    values: &'a [T; N],
}

fn default_frame_label(frame: &Frame<'_>) -> &'static str {
    assert_eq!(frame.values, &[1, 2]);
    frame.type_label()
}

fn main() {
    assert_eq!(Marker.type_label(), "Marker");

    let default_frame = Frame { values: &[1, 2] };
    assert_eq!(default_frame_label(&default_frame), "Frame");

    let non_default = Frame::<u16, 3> { values: &[3, 4, 5] };
    assert_eq!(non_default.values, &[3_u16, 4, 5]);
    assert_eq!(non_default.type_label(), "Frame");

    println!("verified a plain type and two generic Frame instantiations");
}
```

Run the following in PowerShell 7 from the scratch directory. The block applies two temporary changes to the macro, checks Cargo's JSON diagnostics, and restores the original source before running the consumer. Omit `--offline` if the pinned packages need to be fetched.

```powershell
$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $false
$macroPath = Join-Path (Get-Location).Path 'label-derive/src/lib.rs'
$original = [IO.File]::ReadAllText($macroPath)
$split = '    let (impl_generics, type_generics, where_clause) = generics.split_for_impl();'
$header = 'impl #impl_generics TypeLabel for #ident #type_generics #where_clause'
if (!$original.Contains($split) -or !$original.Contains($header)) {
    throw 'Save the macro source as shown.'
}

$cargoCases = @(
    @{
        Name = 'missing generics'
        Expected = 'E0726'
        Source = $original.Replace($split, '    let _ = generics;').Replace(
            $header, 'impl TypeLabel for #ident'
        )
    }
    @{
        Name = 'missing where clause'
        Expected = 'E0277'
        Source = $original.Replace($split, $split.Replace('where_clause', '_')).Replace(
            $header, $header.Replace(' #where_clause', '')
        )
    }
)

cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { throw 'Lockfile generation failed.' }
try {
    foreach ($case in $cargoCases) {
        [IO.File]::WriteAllText($macroPath, $case.Source)
        $messages = @(cargo check --locked --offline --message-format=json)
        $exitCode = $LASTEXITCODE
        $codes = @($messages | ConvertFrom-Json | Where-Object {
            $_.reason -eq 'compiler-message' -and $_.message.level -eq 'error'
        } | ForEach-Object { $_.message.code.code } | Where-Object { $_ } | Sort-Object -Unique)
        if ($exitCode -eq 0 -or $case.Expected -notin $codes) {
            throw "Unexpected diagnostics for $($case.Name): $($codes -join ', ')"
        }
        [pscustomobject]@{ Case = $case.Name; Exit = $exitCode; Codes = $codes } |
            ConvertTo-Json -Compress
    }
}
finally {
    [IO.File]::WriteAllText($macroPath, $original)
}

cargo run --locked --offline
if ($LASTEXITCODE -ne 0) { throw 'The corrected derive failed.' }
```

The broken builds report `E0726` for omitted generics and `E0277` for the omitted predicate on Rust 1.99.1. The restored build exits successfully after assertions check a plain type, the default generic arguments, and a different type and const argument.

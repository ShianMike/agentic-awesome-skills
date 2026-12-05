---
name: rust-osstring-lossy-key-collisions
description: Keep distinct Windows Rust OsString keys when display conversion is lossy. Reproduce a Unicode replacement collision and verify native lookup.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-03"
tags: [rust, windows, osstring, data-integrity, testing]
---

# Rust Windows native string keys

## When to Use

- A Windows Rust application converts native names to strings before indexing or deduplication.
- Different `OsString` values share a display label containing the Unicode replacement character.
- A cache or metadata record needs to preserve exact native names across lookups.

## Prerequisites

- Identify the component receiving the `OsStr` or `OsString` and the one using its display text.
- Confirm whether identity means exact native spelling, a filesystem object, or a normalized application identifier.
- Use a Windows Rust toolchain for the worked example.

## Workflow

1. **Trace the conversion before insertion.** Find where `to_string_lossy` is used to produce a map key, lookup value, or exported identifier. Check which native data reached that call.
2. **Reproduce an exact native-key collision.** Create two different Windows code-unit sequences containing unpaired surrogates and a third containing a literal replacement character. Verify that the native values differ and that display conversion yields the same text.
3. **Keep the native representation for exact keys.** Store `OsString` and use a borrowed `&OsStr` for lookup. Convert to a display string when rendering a label. If a consumer requires valid Unicode, handle the `None` from `to_str` as part of its explicit input policy.
4. **Verify every lookup and update.** Assert that each key has a distinct value, updating one does not affect the others, and the native representation can round-trip through `encode_wide` and `from_wide` where needed.
5. **Check data storage and identity requirements.** If names cross a platform or storage boundary, specify the encoded format and verify lossless round trips. If identity is a filesystem object, use the application's filesystem identity strategy and verify aliases independently.

## Example

Run [Verify distinct Windows native keys](references/verify-distinct-windows-native-keys.md). Two unpaired surrogates and a literal replacement character yield one display label. Native keys preserve three entries and separate updates.

## Limitations

- The fixture uses exact native string equality and no filesystem calls. Filesystem case handling and aliases require their own tests.
- The Windows-specific APIs in the example operate on UTF-16 code units. Design platform-specific encodings explicitly if persisting them.
- Display labels can still look identical. A UI may need a separate disambiguation policy if users select among them.

## Safety and Side Effects

- Run the example in a scratch directory. It compiles one local executable and uses synthetic values in memory.
- Review any existing persisted lossy keys before changing the storage format. Recover distinct source identities from original data when available.
- Keep raw or identifying names out of diagnostics when the application requires privacy. Synthetic key collisions suffice for regression tests.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [OsStr display conversion](https://doc.rust-lang.org/std/ffi/struct.OsStr.html#method.to_string_lossy)
- [Windows OsStringExt::from_wide](https://doc.rust-lang.org/std/os/windows/ffi/trait.OsStringExt.html#tymethod.from_wide)
- [Windows OsStrExt::encode_wide](https://doc.rust-lang.org/std/os/windows/ffi/trait.OsStrExt.html#tymethod.encode_wide)

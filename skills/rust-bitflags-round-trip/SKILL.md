---
name: rust-bitflags-round-trip
description: Preserve unknown Rust bitflags across edits to a versioned binary field. Choose strict validation or lossless round trips according to the format.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, bitflags, compatibility, binary-formats]
---

# Rust Bitflags Round Trip

## When to Use

- An editor reads a flag field written by a newer version, changes a known flag, and saves it.
- A bitflags parser discards unrecognized bits that the format requires it to preserve.
- An FFI or file format defines which unsupported bits should be retained, cleared, or rejected.

## Prerequisites

- The raw field width and byte order and the intended compatibility policy.
- The package's resolved `bitflags` version and the encoding used by the reader and writer.
- A fixture with at least one implemented flag and one bit outside the version's named mask.

## 1. Identify the format policy

- Check the specification for the behavior of unrecognized or reserved bits. Establish which operations may interpret them and which must preserve them.
- Trace deserialize, internal mutations, and serialize. `from_bits_truncate` can silently drop an unrecognized bit before a later export sees it.
- Use `from_bits` when unexpected bits are invalid. Use `from_bits_retain` when the application's editing contract preserves unrecognized bits.
- Keep behavior decisions tied to explicitly supported flags. Preserve opaque bits for round-trip data when the format permits them.

## 2. Preserve bits when changing known flags

- Audit masks and operations as well as the decoder. Bitflags operations such as complement can truncate unknown bits even after `from_bits_retain`.
- Change named flags with operations that preserve the rest of the field. For an integer representation, use an explicit mask and serialize the complete resulting field.
- Keep width and byte order consistent with the underlying format.
- For externally defined flags that allow all bit positions, evaluate the crate's unnamed-mask convention. Adding an unnamed mask affects `all()` and complement. Check callers that use those operations.

## 3. Verify the round trip

- Build input with separate known and future bits. Compare bytes after a known-bit change and after a no-op read and write.
- Add a strict rejection check if the same code supports a closed format.
- Exercise any intermediate JSON, text, or database representation that serializes the field between reads and writes.
- Verify the real writer leaves unrelated fields intact before changing a compatibility-sensitive editor.

## Example

Run [Preserve flags from a newer writer](references/preserve-flags-from-a-newer-writer.md). It reproduces a lost bit, verifies named-flag mutations preserve that bit, and checks complement behavior.

## Limitations

- The fixture uses a synthetic little-endian integer field. Actual wire and storage contracts need their own fixtures.
- A future flag can be preserved as data. Interpreting it requires the corresponding format definition.

## Safety and Side Effects

- Run the example in a scratch Cargo project. It uses synthetic bytes and local build artifacts.
- A real editor can rewrite compatibility-sensitive data. Verify round-trip behavior on a copy before writing a stored artifact.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Rust systems programming project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [Bitflags known and unknown bits](https://docs.rs/bitflags/latest/bitflags/#known-and-unknown-bits)
- [Bitflags externally defined flags](https://docs.rs/bitflags/latest/bitflags/#externally-defined-flags)
- [Bitflags parsing and operations](https://docs.rs/bitflags/latest/bitflags/trait.Flags.html)

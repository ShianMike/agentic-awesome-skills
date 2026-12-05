# Preserve flags from a newer writer

A little-endian two-byte field begins with `01 10`. The low byte marks a layer visible. The high byte contains a future flag. An older editor clears visibility and sets the named lock bit while preserving the high byte.

Truncation returns `02 00`. Retaining the original bits and then using named flag mutations returns `02 10`. A complementary mask built with `!` loses the high bit in the tested version, so retention must be verified through the whole edit.

Create a scratch directory with a `src` subdirectory. Save these blocks as `Cargo.toml` and `src/main.rs`.

```toml
[package]
name = "bitflags-round-trip-example"
version = "0.1.0"
edition = "2021"

[dependencies]
bitflags = "=2.13.2"
```

```rust
use bitflags::bitflags;

bitflags! {
    #[derive(Debug, Clone, Copy, PartialEq, Eq)]
    struct LayerFlags: u16 {
        const VISIBLE = 0x0001;
        const LOCKED = 0x0002;
    }
}

const ORIGINAL: [u8; 2] = [0x01, 0x10];
const UPDATED: [u8; 2] = [0x02, 0x10];

fn replace_known_flags(mut flags: LayerFlags) -> [u8; 2] {
    flags.remove(LayerFlags::VISIBLE);
    flags.insert(LayerFlags::LOCKED);
    flags.bits().to_le_bytes()
}

fn main() {
    let raw = u16::from_le_bytes(ORIGINAL);
    assert!(LayerFlags::from_bits(raw).is_none());

    let truncated = LayerFlags::from_bits_truncate(raw);
    assert_eq!(replace_known_flags(truncated), [0x02, 0x00]);

    let retained = LayerFlags::from_bits_retain(raw);
    assert!(retained.contains(LayerFlags::VISIBLE));
    assert_eq!(retained.bits().to_le_bytes(), ORIGINAL);
    assert_eq!(replace_known_flags(retained), UPDATED);

    let masked = (retained & !LayerFlags::VISIBLE) | LayerFlags::LOCKED;
    assert_eq!(masked.bits().to_le_bytes(), [0x02, 0x00]);
    println!("strict=rejected truncated=0200 retained=0210 complement_mask=0200");
}
```

Run these commands from the scratch directory. Omit `--offline` if the pinned crate needs to be fetched.

```text
cargo generate-lockfile --offline
cargo run --locked --offline
```

The fixtures assert strict rejection, a no-op byte-for-byte round trip, stable output after a known-bit edit, and the destructive result from a complement-based mutation.

# Decode all gzip members

Two gzip members are created independently from `alpha\n` and `beta\n` and then concatenated. `read::GzDecoder` returns success with the first six bytes. `MultiGzDecoder` returns the complete eleven-byte payload.

The fixture flips a bit in the second member's checksum, which occupies the first four bytes of its eight-byte gzip trailer. The complete-file decoder must reject it. A separate input places the raw field `NEXT` after the first member and verifies that a buffered single-member decoder preserves those four bytes for the next parser.

Create a scratch directory with a `src` subdirectory. Save the two blocks as `Cargo.toml` and `src/main.rs`.

```toml
[package]
name = "gzip-members-example"
version = "0.1.0"
edition = "2021"

[dependencies]
flate2 = "=1.1.11"
```

```rust
use flate2::bufread::GzDecoder as BufferedMember;
use flate2::read::{GzDecoder, MultiGzDecoder};
use flate2::write::GzEncoder;
use flate2::Compression;
use std::io::{self, BufReader, Read, Write};

fn member(input: &[u8]) -> io::Result<Vec<u8>> {
    let mut encoder = GzEncoder::new(Vec::new(), Compression::default());
    encoder.write_all(input)?;
    encoder.finish()
}

fn decode_file(input: &[u8]) -> io::Result<Vec<u8>> {
    let mut prepared = Vec::new();
    MultiGzDecoder::new(input).read_to_end(&mut prepared)?;
    Ok(prepared)
}

fn main() -> io::Result<()> {
    let first = member(b"alpha\n")?;
    let second = member(b"beta\n")?;
    let all_members = [first.as_slice(), second.as_slice()].concat();

    let mut single = Vec::new();
    GzDecoder::new(all_members.as_slice()).read_to_end(&mut single)?;
    assert_eq!(single, b"alpha\n");

    let complete = decode_file(&all_members)?;
    assert_eq!(complete, b"alpha\nbeta\n");

    let mut damaged = all_members;
    let final_crc_start = damaged.len() - 8;
    damaged[final_crc_start] ^= 1;
    let rejected_damage = decode_file(&damaged).is_err();
    assert!(rejected_damage, "a damaged second member must fail");

    let framed = [first.as_slice(), b"NEXT"].concat();
    let mut member_decoder = BufferedMember::new(BufReader::new(framed.as_slice()));
    let mut member_body = Vec::new();
    member_decoder.read_to_end(&mut member_body)?;
    assert_eq!(member_body, b"alpha\n");

    let mut following_field = Vec::new();
    member_decoder
        .into_inner()
        .read_to_end(&mut following_field)?;
    assert_eq!(following_field, b"NEXT");

    println!(
        "single_bytes={} complete_bytes={} damaged_rejected={} following_bytes={}",
        single.len(),
        complete.len(),
        rejected_damage,
        following_field.len()
    );
    Ok(())
}
```

Run these commands from the scratch directory. Omit `--offline` if the pinned package and its dependencies need to be fetched.

```text
cargo generate-lockfile --offline
cargo run --locked --offline
```

The assertions check exact decoded bytes, the second-member integrity failure, and the following framed field. A successful run prints `single_bytes=6 complete_bytes=11 damaged_rejected=true following_bytes=4`.

The worked example stages outputs in memory. In a file importer, read through clean end of stream before publishing the staged output and verify the destination's commit behavior separately.

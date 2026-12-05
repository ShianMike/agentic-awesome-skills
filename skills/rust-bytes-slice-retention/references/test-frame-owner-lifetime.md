# Test the lifetime of a Bytes frame owner

Run in an empty Cargo project. The parser finds an eight-byte label inside a 256 KiB frame and retains it. The fixture records when the frame's custom owner drops. Both paths check the exact retained bytes.

Save as `Cargo.toml`.

```toml
[package]
name = "bytes-slice-retention-example"
version = "0.1.0"
edition = "2021"

[dependencies]
bytes = "=1.12.2"
```

Save as `src/main.rs`.

```rust
use bytes::Bytes;
use std::sync::{
    atomic::{AtomicUsize, Ordering},
    Arc,
};

const FRAME_SIZE: usize = 256 * 1024;
const START: usize = 32;
const LABEL: &[u8] = b"job-1042";

struct Frame {
    data: Vec<u8>,
    drops: Arc<AtomicUsize>,
}

impl AsRef<[u8]> for Frame {
    fn as_ref(&self) -> &[u8] {
        &self.data
    }
}

impl Drop for Frame {
    fn drop(&mut self) {
        self.drops.fetch_add(1, Ordering::Relaxed);
    }
}

fn frame(drops: &Arc<AtomicUsize>) -> Bytes {
    let mut data = vec![0; FRAME_SIZE];
    data[START..START + LABEL.len()].copy_from_slice(LABEL);
    Bytes::from_owner(Frame {
        data,
        drops: Arc::clone(drops),
    })
}

fn retained_slice() {
    let drops = Arc::new(AtomicUsize::new(0));
    let frame = frame(&drops);
    assert_eq!(frame.len(), FRAME_SIZE);
    let cached = frame.slice(START..START + LABEL.len());
    drop(frame);

    assert_eq!(cached.len(), LABEL.len());
    assert_eq!(cached.as_ref(), LABEL);
    assert_eq!(drops.load(Ordering::Relaxed), 0);

    drop(cached);
    assert_eq!(drops.load(Ordering::Relaxed), 1);
}

fn independent_copy() {
    let drops = Arc::new(AtomicUsize::new(0));
    let frame = frame(&drops);
    let view = frame.slice(START..START + LABEL.len());
    let cached = Bytes::copy_from_slice(&view);
    drop(view);
    drop(frame);

    assert_eq!(drops.load(Ordering::Relaxed), 1);
    assert_eq!(cached.as_ref(), LABEL);
    drop(cached);
    assert_eq!(drops.load(Ordering::Relaxed), 1);
}

fn main() {
    retained_slice();
    independent_copy();
    println!("The small view held its frame and the independent copy let the frame drop");
}
```

Run `cargo run`. The owned frame remains live while a shared slice exists. The first drop counter becomes one only after the cache slice is dropped. In the second case, the independent label remains readable after the view and frame are dropped, and the frame counter is already one.

To reproduce the failed expectation, change the first drop-counter assertion from zero to one. The program will report that the owner is still live while the tiny slice exists.

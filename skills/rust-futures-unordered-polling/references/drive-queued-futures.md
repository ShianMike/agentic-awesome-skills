# Drive queued futures

Run this example in an empty Cargo project. A queued job sends an acknowledgement when it first runs. Awaiting the acknowledgement alone reaches a virtual deadline with the job still queued. The second await drives the job stream alongside its signal.

Save as `Cargo.toml`.

```toml
[package]
name = "futures-unordered-polling-example"
version = "0.1.0"
edition = "2021"

[dependencies]
futures-util = { version = "=0.3.34", default-features = false, features = ["std", "async-await"] }
tokio = { version = "=1.54.1", features = ["rt", "sync", "time", "test-util"] }
```

Save as `src/main.rs`.

```rust
use futures_util::{
    future::join,
    stream::{FuturesUnordered, StreamExt},
};
use std::time::Duration;
use tokio::{runtime::Builder, sync::oneshot, time::timeout};

const WAIT: Duration = Duration::from_secs(1);

async fn check_progress() {
    let (prepared, mut preparation) = oneshot::channel();
    let mut pending = FuturesUnordered::new();
    pending.push(async move {
        prepared.send("prepared").unwrap();
        42_u32
    });

    assert!(timeout(WAIT, &mut preparation).await.is_err());
    assert_eq!(pending.len(), 1);

    let (signal, result) = timeout(WAIT, join(preparation, pending.next()))
        .await
        .expect("polling the stream and signal together should complete");
    assert_eq!(signal.unwrap(), "prepared");
    assert_eq!(result, Some(42));
    assert!(pending.is_empty());
}

fn main() {
    Builder::new_current_thread()
        .enable_time()
        .start_paused(true)
        .build()
        .unwrap()
        .block_on(check_progress());
    println!(
        "The queued job stayed idle until the stream was polled, then sent its signal and result"
    );
}
```

Run `cargo run`. The first assertion should observe the timeout even though the set holds one future. Its wait borrows the receiving half of the channel, so the following step can still receive the acknowledgement. The joint await should return `"prepared"` and `Some(42)` and leave the set empty.

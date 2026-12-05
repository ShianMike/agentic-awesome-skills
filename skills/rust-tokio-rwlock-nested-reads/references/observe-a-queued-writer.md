# Observe a queued writer

A read sees revision 1. The fixture queues a writer while that read guard is held. A helper can render the protected value from the first guard. A separate read request made at the same point would wait behind the writer. Tested on Windows with Rust 1.99.1 and Tokio 1.54.1.

## Create a scratch crate

Save the following manifest as `Cargo.toml`.

```toml
[package]
name = "tokio-rwlock-nested-read-example"
version = "0.1.0"
edition = "2021"

[dependencies]
tokio = { version = "=1.54.1", features = ["rt", "sync"] }
```

Save this program as `src/main.rs`.

```rust
use std::future::{poll_fn, Future};
use std::pin::Pin;
use std::task::Poll;
use tokio::sync::RwLock;

async fn poll_once<F: Future>(mut future: Pin<&mut F>) -> Poll<F::Output> {
    poll_fn(|context| Poll::Ready(future.as_mut().poll(context))).await
}

fn render(revision: &u32) -> String {
    format!("revision {revision}")
}

async fn verify() {
    let state = RwLock::new(1_u32);
    let first = state.read().await;

    let mut writer = Box::pin(state.write());
    assert!(poll_once(writer.as_mut()).await.is_pending());
    assert!(state.try_read().is_err());

    let before = render(&first);
    assert_eq!(before, "revision 1");
    drop(first);

    let mut updated = writer.await;
    *updated = 2;
    drop(updated);

    let latest = state.read().await;
    let after = render(&latest);
    assert_eq!(after, "revision 2");
    println!("queued_writer=true before={before:?} after={after:?}");
}

fn main() {
    tokio::runtime::Builder::new_current_thread()
        .build()
        .unwrap()
        .block_on(verify());
}
```

## Reproduce the nested acquisition

In a scratch copy, replace the first render call.

```diff
-    let before = render(&first);
+    let mut nested = Box::pin(state.read());
+    let observed = poll_once(nested.as_mut()).await;
+    println!("nested_poll_pending={}", observed.is_pending());
+    let Poll::Ready(nested_guard) = observed else {
+        panic!("second read cannot advance while the writer is queued");
+    };
+    let before = render(&nested_guard);
+    drop(nested_guard);
```

Run the commands from the crate directory.

```powershell
cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
cargo run --locked --offline
```

The pinned dependencies must be present in Cargo's local cache. Populate it from the configured registry first if needed.

The test printed `nested_poll_pending=true`. The nested read could not advance while the writer was queued and the first guard remained held. The assertion failed with exit code 101. The test polls once so it can observe the condition without waiting indefinitely.

## Verify the helper and writer

Restore the complete Rust block and rerun `cargo run --locked --offline`.

```text
queued_writer=true before="revision 1" after="revision 2"
```

The helper rendered the original value through the outer read guard. The queued writer then updated the value after that guard was released. The fixture checks one lock and two observations in a controlled order.

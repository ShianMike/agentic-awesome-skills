# Verify shared and reserved Tokio semaphore permits

Run in a scratch Cargo project. Both cases have three total permits and begin with two in use. The first checks the request order on one fair queue. The second reserves a permit for small requests while continuing to queue bulk requests independently.

Save as `Cargo.toml`.

```toml
[package]
name = "tokio-semaphore-fairness-example"
version = "0.1.0"
edition = "2021"

[dependencies]
tokio = { version = "=1.54.1", features = ["rt", "sync"] }
```

Save as `src/main.rs`.

```rust
use std::{
    future::{poll_fn, Future},
    pin::{pin, Pin},
    task::Poll,
};
use tokio::{runtime::Builder, sync::Semaphore};

async fn poll_once<F: Future>(mut future: Pin<&mut F>) -> Poll<F::Output> {
    poll_fn(|context| Poll::Ready(future.as_mut().poll(context))).await
}

async fn check_shared_pool() {
    let permits = Semaphore::new(3);
    let active_bulk = permits.acquire_many(2).await.unwrap();
    assert_eq!(permits.available_permits(), 1);

    let mut bulk = pin!(permits.acquire_many(2));
    assert!(poll_once(bulk.as_mut()).await.is_pending());
    assert_eq!(permits.available_permits(), 0);
    let mut small = pin!(permits.acquire());
    assert!(poll_once(small.as_mut()).await.is_pending());

    drop(active_bulk);
    let Poll::Ready(Ok(bulk_guard)) = poll_once(bulk.as_mut()).await else {
        panic!("bulk acquisition should complete after release");
    };
    let Poll::Ready(Ok(small_guard)) = poll_once(small.as_mut()).await else {
        panic!("small acquisition should complete after the bulk request");
    };
    assert_eq!(permits.available_permits(), 0);
    drop(bulk_guard);
    drop(small_guard);
    assert_eq!(permits.available_permits(), 3);
}

async fn check_reserved_pools() {
    let bulk_pool = Semaphore::new(2);
    let small_pool = Semaphore::new(1);
    let active_bulk = bulk_pool.acquire_many(2).await.unwrap();

    let mut bulk = pin!(bulk_pool.acquire_many(2));
    assert!(poll_once(bulk.as_mut()).await.is_pending());
    let mut small = pin!(small_pool.acquire());
    let Poll::Ready(Ok(small_guard)) = poll_once(small.as_mut()).await else {
        panic!("the reserved small permit should be available");
    };
    assert_eq!(bulk_pool.available_permits(), 0);
    assert_eq!(small_pool.available_permits(), 0);

    drop(active_bulk);
    let Poll::Ready(Ok(bulk_guard)) = poll_once(bulk.as_mut()).await else {
        panic!("bulk acquisition should complete after release");
    };
    drop(bulk_guard);
    drop(small_guard);
    assert_eq!(bulk_pool.available_permits(), 2);
    assert_eq!(small_pool.available_permits(), 1);
}

fn main() {
    Builder::new_current_thread()
        .build()
        .unwrap()
        .block_on(async {
            check_shared_pool().await;
            check_reserved_pools().await;
        });
    println!("The shared queue blocked the small request and one reserved permit let it proceed");
}
```

Run `cargo run`. In the shared pool, one permit is available before the queued bulk request reserves it. The later small request stays pending. After the active bulk operation releases its permits, both queued acquisitions succeed and all three permits return when their guards drop.

In the second case, the small request uses its reserved permit while the bulk request waits. Releasing the active bulk operation lets the queued bulk request complete. The total limit remains three.

# Retry a cancelled Tokio OnceCell initializer

Run in a scratch Cargo project. Both cases use the same initializer schedule. The first attempt applies a simulated write and then waits beyond its deadline. The second attempt completes initialization. A third call verifies the cache hit by providing an initializer that would panic if polled.

Save as `Cargo.toml`.

```toml
[package]
name = "tokio-oncecell-cancellation-example"
version = "0.1.0"
edition = "2021"

[dependencies]
tokio = { version = "=1.54.1", features = ["rt", "sync", "time", "test-util"] }
```

Save as `src/main.rs`.

```rust
use std::{
    cell::{Cell, RefCell},
    collections::HashMap,
    future::pending,
    time::Duration,
};
use tokio::{runtime::Builder, sync::OnceCell, time::timeout};

const WAIT: Duration = Duration::from_secs(1);
const VALUE: u32 = 42;

async fn exercise_initializer(create: impl Fn() -> u32) {
    let cell = OnceCell::new();
    let attempts = Cell::new(0);

    let first = timeout(
        WAIT,
        cell.get_or_init(|| async {
            attempts.set(attempts.get() + 1);
            let result = create();
            pending::<()>().await;
            result
        }),
    )
    .await;
    assert!(first.is_err());
    assert_eq!(attempts.get(), 1);
    assert!(cell.get().is_none());

    let second = timeout(
        WAIT,
        cell.get_or_init(|| async {
            attempts.set(attempts.get() + 1);
            create()
        }),
    )
    .await
    .unwrap();
    assert_eq!(*second, VALUE);
    assert_eq!(attempts.get(), 2);

    let cached = cell
        .get_or_init(|| async { panic!("initialized cell should use its cached value") })
        .await;
    assert_eq!(*cached, VALUE);
    assert_eq!(attempts.get(), 2);
}

async fn check_writes() {
    let unconditional_writes = Cell::new(0);
    exercise_initializer(|| {
        unconditional_writes.set(unconditional_writes.get() + 1);
        VALUE
    })
    .await;
    assert_eq!(unconditional_writes.get(), 2);

    let resources = RefCell::new(HashMap::new());
    let keyed_writes = Cell::new(0);
    let resource_key = "report-cache";
    exercise_initializer(|| {
        *resources
            .borrow_mut()
            .entry(resource_key)
            .or_insert_with(|| {
                keyed_writes.set(keyed_writes.get() + 1);
                VALUE
            })
    })
    .await;
    assert_eq!(keyed_writes.get(), 1);
    assert_eq!(resources.borrow().get(resource_key), Some(&VALUE));
}

fn main() {
    Builder::new_current_thread()
        .enable_time()
        .start_paused(true)
        .build()
        .unwrap()
        .block_on(check_writes());
    println!("Both paths retried initialization and the stable resource key kept one write");
}
```

Run `cargo run`. The clock is paused, so the timeout advances in virtual time. Each first attempt executes once and leaves the cell empty. The second attempt returns `42` and the third call reads it. The unconditional operation runs twice. The keyed operation returns the previously created resource on retry and records one write.

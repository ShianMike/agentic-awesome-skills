# Stop an already-running Tokio blocking task at a checkpoint

Run in a scratch Cargo project. The blocking closure acknowledges startup and waits for a local channel message. The caller attempts to abort the running task, sets a stop flag, and then allows the closure to continue. The closure checks the flag only in the cooperative case. All fixture waits have finite bounds.

Save as `Cargo.toml`.

```toml
[package]
name = "tokio-blocking-cancellation-example"
version = "0.1.0"
edition = "2021"

[dependencies]
tokio = { version = "=1.54.1", features = ["rt", "sync", "time"] }
```

Save as `src/main.rs`.

```rust
use std::{
    sync::{
        atomic::{AtomicBool, AtomicUsize, Ordering},
        mpsc, Arc,
    },
    time::Duration,
};
use tokio::{
    runtime::Builder,
    sync::{oneshot, Semaphore},
    task::spawn_blocking,
    time::timeout,
};

const WAIT: Duration = Duration::from_secs(5);

#[derive(Debug, PartialEq, Eq)]
enum Outcome {
    Completed,
    CancelledAtCheckpoint,
}

async fn exercise(cooperative: bool) -> (Outcome, usize) {
    let permits = Arc::new(Semaphore::new(1));
    let permit = Arc::clone(&permits).acquire_owned().await.unwrap();
    let stop = Arc::new(AtomicBool::new(false));
    let stop_signal = Arc::clone(&stop);
    let writes = Arc::new(AtomicUsize::new(0));
    let worker_writes = Arc::clone(&writes);
    let (started, waiting_for_start) = oneshot::channel();
    let (continue_work, checkpoint) = mpsc::channel();

    let worker = spawn_blocking(move || {
        let _permit = permit;
        started.send(()).unwrap();
        checkpoint.recv_timeout(WAIT).expect("checkpoint release");

        if cooperative && stop_signal.load(Ordering::Acquire) {
            return Outcome::CancelledAtCheckpoint;
        }
        worker_writes.fetch_add(1, Ordering::Relaxed);
        Outcome::Completed
    });
    timeout(WAIT, waiting_for_start).await.unwrap().unwrap();

    worker.abort();
    assert_eq!(permits.available_permits(), 0);
    stop.store(true, Ordering::Release);
    continue_work.send(()).unwrap();

    let observed = timeout(WAIT, worker).await.unwrap().unwrap();
    assert_eq!(permits.available_permits(), 1);
    (observed, writes.load(Ordering::Relaxed))
}

fn main() {
    Builder::new_current_thread()
        .enable_time()
        .build()
        .unwrap()
        .block_on(async {
            assert_eq!(exercise(false).await, (Outcome::Completed, 1));
            assert_eq!(exercise(true).await, (Outcome::CancelledAtCheckpoint, 0));
        });
    println!("Abort left the worker running and the cooperative checkpoint stopped its write");
}
```

Run `cargo run`. The noncooperative worker records one write after the abort request. The cooperative worker exits at its checkpoint and records zero writes. Each worker retains the sole resource permit after abort and returns it when the joined closure exits. To reproduce the failed expectation, replace the first expected outcome with `(Outcome::CancelledAtCheckpoint, 0)`.

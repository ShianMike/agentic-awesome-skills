# Notify after a Rust atomic update succeeds

Use a scratch directory and Rust 1.95 or later. The update tries to increment a count with a limit of three. Local channels ensure another writer stores a different value after the closure reads zero. The closure's first proposal cannot commit against its stale input. The fixture uses finite waits, and the two notifications represent synthetic local effects.

Save as `main.rs`.

```rust
use std::{
    sync::{
        atomic::{AtomicUsize, Ordering::Relaxed},
        mpsc,
    },
    thread,
    time::Duration,
};

const LIMIT: usize = 3;
const WAIT: Duration = Duration::from_secs(5);

fn exercise(peer_value: usize, notify_inside: bool) -> (Result<usize, usize>, usize, usize) {
    let slots = AtomicUsize::new(0);
    let mut notifications = 0;
    let (candidate_ready, first_candidate) = mpsc::channel();
    let (peer_updated, peer_done) = mpsc::channel();

    let updated = thread::scope(|scope| {
        let slots = &slots;
        let peer = scope.spawn(move || {
            first_candidate.recv_timeout(WAIT).unwrap();
            slots.store(peer_value, Relaxed);
            peer_updated.send(()).unwrap();
        });

        let mut first = true;
        let result = slots.try_update(Relaxed, Relaxed, |current| {
            let proposed = (current < LIMIT).then(|| current + 1);
            if notify_inside && proposed.is_some() {
                notifications += 1;
            }
            if first {
                first = false;
                assert_eq!(current, 0);
                candidate_ready.send(()).unwrap();
                peer_done.recv_timeout(WAIT).unwrap();
            }
            proposed
        });

        peer.join().unwrap();
        result
    });
    if !notify_inside && updated.is_ok() {
        notifications += 1;
    }

    (updated, slots.load(Relaxed), notifications)
}

fn main() {
    let (result, slots, notifications) = exercise(1, true);
    assert_eq!((result, slots), (Ok(1), 2));
    assert!(notifications >= 2);

    assert_eq!(exercise(1, false), (Ok(1), 2, 1));
    assert_eq!(exercise(LIMIT, false), (Err(LIMIT), LIMIT, 0));
    println!("The forced retry duplicated the old notification and the fixed path emitted once");
}
```

Run from Windows PowerShell.

```powershell
rustc --edition 2021 main.rs -o atomic-update-example.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\atomic-update-example.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
```

The first path proposes an increment twice or more and therefore counts at least two notifications. The committed previous value is one and the final value is two. Checking the operation's return value before emitting yields one notification under the same schedule. When the competing writer reaches the limit, the update returns `Err(3)`, leaves the count at three, and emits zero notifications.

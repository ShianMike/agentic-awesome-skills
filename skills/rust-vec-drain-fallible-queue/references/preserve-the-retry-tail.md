# Preserve the retry tail after a failed submission

Use a scratch directory. The sink records accepted IDs and can reject an ID before recording it. The legacy loop drains all pending work. The corrected FIFO loop removes an item after the sink acknowledges success.

Save as `main.rs`.

```rust
use std::collections::VecDeque;

#[derive(Debug, PartialEq, Eq)]
struct Blocked(u32);

#[derive(Default)]
struct Sink {
    pause_at: Option<u32>,
    accepted: Vec<u32>,
}

impl Sink {
    fn submit(&mut self, id: u32) -> Result<(), Blocked> {
        if self.pause_at == Some(id) {
            return Err(Blocked(id));
        }
        self.accepted.push(id);
        Ok(())
    }
}

fn drain_batch(pending: &mut Vec<u32>, sink: &mut Sink) -> Result<(), Blocked> {
    for id in pending.drain(..) {
        sink.submit(id)?;
    }
    Ok(())
}

fn submit_pending(pending: &mut VecDeque<u32>, sink: &mut Sink) -> Result<(), Blocked> {
    while let Some(&id) = pending.front() {
        sink.submit(id)?;
        pending.pop_front();
    }
    Ok(())
}

fn main() {
    let mut drained = vec![10, 20, 30];
    let mut legacy_sink = Sink {
        pause_at: Some(20),
        ..Sink::default()
    };
    assert_eq!(
        drain_batch(&mut drained, &mut legacy_sink),
        Err(Blocked(20))
    );
    assert_eq!(legacy_sink.accepted, [10]);
    assert!(drained.is_empty());

    let mut pending = VecDeque::from([10, 20, 30]);
    let mut sink = Sink {
        pause_at: Some(20),
        ..Sink::default()
    };
    assert_eq!(submit_pending(&mut pending, &mut sink), Err(Blocked(20)));
    assert_eq!(sink.accepted, [10]);
    assert_eq!(pending, [20, 30]);

    assert_eq!(submit_pending(&mut pending, &mut sink), Err(Blocked(20)));
    assert_eq!(sink.accepted, [10]);
    assert_eq!(pending, [20, 30]);

    sink.pause_at = None;
    assert_eq!(submit_pending(&mut pending, &mut sink), Ok(()));
    assert!(pending.is_empty());
    assert_eq!(submit_pending(&mut pending, &mut sink), Ok(()));
    assert_eq!(sink.accepted, [10, 20, 30]);
    println!("The queue retained work after the rejection and the retry delivered each ID once");
}
```

Run from Windows PowerShell.

```powershell
rustc --edition 2021 main.rs -o retry-tail-example.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\retry-tail-example.exe
```

With the draining iterator, the sink accepts `10` and the queue becomes empty after rejecting `20`. Comparing the drained queue with `[20, 30]` reproduces the failure. The corrected loop keeps that pair pending across repeat rejection. After the sink recovers, it accepts `20` and `30` once and in order.

# Retire closed select branches

A jobs channel contains `7` and a control channel contains `42`. Both senders are dropped before the loop runs. The biased select prioritizes jobs, so the first operation drains `7` and the next reports job closure. Leaving jobs in the select set makes closure win again while `42` is still queued.

The corrected loop replaces each closed receiver with a `never()` receiver. It counts active inputs and returns after both have reported closure.

Create a scratch directory with a `src` subdirectory. Save the two blocks as `Cargo.toml` and `src/main.rs`.

```toml
[package]
name = "crossbeam-disconnect-example"
version = "0.1.0"
edition = "2021"

[dependencies]
crossbeam-channel = "=0.5.17"
```

```rust
use crossbeam_channel::{bounded, never, select_biased, Receiver};

#[derive(Debug, PartialEq, Eq)]
enum Event {
    Job(u8),
    Control(u8),
    JobsClosed,
    ControlClosed,
}

fn next_event(jobs: &Receiver<u8>, control: &Receiver<u8>) -> Event {
    select_biased! {
        recv(jobs) -> result => result.map_or(Event::JobsClosed, Event::Job),
        recv(control) -> result => result.map_or(Event::ControlClosed, Event::Control),
    }
}

fn queued_and_closed() -> (Receiver<u8>, Receiver<u8>) {
    let (job_sender, jobs) = bounded(1);
    let (control_sender, control) = bounded(1);
    job_sender.send(7).unwrap();
    control_sender.send(42).unwrap();
    drop(job_sender);
    drop(control_sender);
    (jobs, control)
}

fn drain(mut jobs: Receiver<u8>, mut control: Receiver<u8>) -> Vec<Event> {
    let mut active_inputs = 2;
    let mut events = Vec::new();

    while active_inputs > 0 {
        let event = next_event(&jobs, &control);
        match event {
            Event::JobsClosed => {
                jobs = never();
                active_inputs -= 1;
            }
            Event::ControlClosed => {
                control = never();
                active_inputs -= 1;
            }
            _ => {}
        }
        events.push(event);
    }
    events
}

fn main() {
    let (jobs, control) = queued_and_closed();
    assert_eq!(next_event(&jobs, &control), Event::Job(7));
    assert_eq!(next_event(&jobs, &control), Event::JobsClosed);
    assert_eq!(next_event(&jobs, &control), Event::JobsClosed);
    assert_eq!(control.len(), 1);

    let (jobs, control) = queued_and_closed();
    let events = drain(jobs, control);
    assert_eq!(
        events,
        [
            Event::Job(7),
            Event::JobsClosed,
            Event::Control(42),
            Event::ControlClosed,
        ]
    );

    let (job_sender, jobs) = bounded(1);
    let (control_sender, control) = bounded(1);
    drop(job_sender);
    drop(control_sender);
    assert_eq!(
        drain(jobs, control),
        [Event::JobsClosed, Event::ControlClosed]
    );

    println!("unretired closure repeated. Retired branches drained both inputs: {events:?}");
}
```

Run the following from the scratch directory. Omit `--offline` if the pinned package and its dependencies need to be fetched.

```text
cargo generate-lockfile --offline
cargo run --locked --offline
```

The program asserts that the unretired receiver repeatedly wins and leaves the control value queued. The corrected loop returns `Job(7), JobsClosed, Control(42), ControlClosed`. An additional case starts with two closed empty inputs and verifies that both closures are recorded before return.

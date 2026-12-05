# Verify event routing with tracing-subscriber

Use an isolated Cargo binary. The two captures stand in for a console and an archive. Each subscriber receives the same four emissions, including a `TRACE` event below both thresholds. The first configuration demonstrates the effect of a global veto. The second asserts delivery separately for each layer.

Put this manifest in `Cargo.toml`.

```toml
[package]
name = "tracing-layer-filters-example"
version = "0.1.0"
edition = "2021"

[dependencies]
tracing = "=0.1.44"
tracing-subscriber = "=0.3.23"
```

Put this program in `src/main.rs`.

```rust
use std::sync::{Arc, Mutex};
use tracing::{Event, Level, Subscriber};
use tracing_subscriber::{
    filter::LevelFilter,
    layer::{Context, SubscriberExt},
    Layer, Registry,
};

type Events = Arc<Mutex<Vec<Level>>>;

#[derive(Clone, Default)]
struct Capture(Events);

impl<S: Subscriber> Layer<S> for Capture {
    fn on_event(&self, event: &Event<'_>, _context: Context<'_, S>) {
        self.0.lock().unwrap().push(*event.metadata().level());
    }
}

fn emit_events() {
    tracing::trace!("fixture detail");
    tracing::debug!("fixture diagnostic");
    tracing::info!("fixture progress");
    tracing::warn!("fixture warning");
}

fn snapshot(capture: &Capture) -> Vec<Level> {
    capture.0.lock().unwrap().clone()
}

fn main() {
    let console = Capture::default();
    let archive = Capture::default();
    let global_threshold = Registry::default()
        .with(console.clone())
        .with(archive.clone())
        .with(LevelFilter::WARN);

    tracing::subscriber::with_default(global_threshold, emit_events);
    assert_eq!(snapshot(&console), [Level::WARN]);
    assert_eq!(snapshot(&archive), [Level::WARN]);
    println!("Global WARN: console and archive both receive WARN");

    let console = Capture::default();
    let archive = Capture::default();
    let individual_thresholds = Registry::default()
        .with(console.clone().with_filter(LevelFilter::WARN))
        .with(archive.clone().with_filter(LevelFilter::DEBUG));

    tracing::subscriber::with_default(individual_thresholds, emit_events);
    assert_eq!(snapshot(&console), [Level::WARN]);
    assert_eq!(snapshot(&archive), [Level::DEBUG, Level::INFO, Level::WARN]);
    println!("Per-layer filters: console receives WARN, archive receives DEBUG, INFO, WARN");
}
```

Run `cargo run`. Both assertions for the global configuration should record `WARN` alone. Then the console should still record `WARN`, and the archive should record `DEBUG`, `INFO`, and `WARN`. Both captures should exclude `TRACE`.

For an application using separate sinks, capture the expected events at each output. Add cases for noisy targets, contextual filters, or reloads when the deployed configuration uses them. The example uses in-memory captures.

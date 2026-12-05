# Replay a saved Rust Proptest failure

Use an empty scratch Cargo project. The property checks that a required number of layout rows covers its input and cannot be reduced further. Integer division rounds down when a remainder needs an extra row. The corrected calculation uses ceiling division. Each phase runs in a fresh process.

Save as `Cargo.toml`.

```toml
[package]
name = "proptest-replay-example"
version = "0.1.0"
edition = "2021"

[dependencies]
proptest = { version = "=1.12.0", default-features = false, features = ["std"] }
```

Save as `src/main.rs`.

```rust
use proptest::{
    prop_assert,
    test_runner::{
        Config, FailurePersistence, FileFailurePersistence, RngSeed, TestError, TestRunner,
    },
};
use std::{cell::Cell, process::ExitCode};

const WIDTH: u16 = 64;
const REGRESSIONS: &str = "proptest-regressions/layout-rows.txt";

fn rows_for(units: u16, fixed: bool) -> u16 {
    if fixed {
        units.div_ceil(WIDTH)
    } else {
        units / WIDTH
    }
}

fn main() -> ExitCode {
    let phase = std::env::args()
        .nth(1)
        .expect("choose discover, replay, or fixed");
    let (cases, fixed) = match phase.as_str() {
        "discover" => (32, false),
        "replay" => (0, false),
        "fixed" => (0, true),
        _ => panic!("unknown phase: {phase}"),
    };
    let persistence = FileFailurePersistence::Direct(REGRESSIONS);
    let before = persistence.load_persisted_failures2(None).len();
    if phase != "discover" {
        assert!(before > 0, "the replay requires a saved seed");
    }

    let config = Config {
        cases,
        max_shrink_iters: 1024,
        rng_seed: RngSeed::Fixed(42),
        failure_persistence: Some(Box::new(persistence)),
        ..Config::default()
    };
    let invocations = Cell::new(0);
    let result = TestRunner::new(config).run(&(1_u16..=512), |units| {
        invocations.set(invocations.get() + 1);
        let rows = rows_for(units, fixed);
        prop_assert!(rows > 0 && rows * WIDTH >= units);
        prop_assert!((rows - 1) * WIDTH < units);
        Ok(())
    });

    assert!(invocations.get() > 0, "the property did not run");
    match result {
        Err(TestError::Fail(_, units)) => {
            assert!(!fixed);
            assert_ne!(units % WIDTH, 0);
            let saved = persistence.load_persisted_failures2(None).len();
            assert!(saved > 0);
            println!("{phase}: failed for input {units} with {saved} persisted seed(s)");
            ExitCode::FAILURE
        }
        Ok(()) => {
            assert!(fixed);
            assert_eq!(before, persistence.load_persisted_failures2(None).len());
            assert_eq!(rows_for(65, fixed), 2);
            println!("fixed: replay passed with zero fresh cases");
            ExitCode::SUCCESS
        }
        Err(error) => panic!("the property runner aborted: {error}"),
    }
}
```

Run from Windows PowerShell. If the listed dependency is missing from the local cache, use `cargo fetch` from the project's trusted registry first.

```powershell
cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
cargo run --locked --offline -- discover
if ($LASTEXITCODE -ne 1) { throw 'Expected the discovered property failure' }
cargo run --locked --offline -- replay
if ($LASTEXITCODE -ne 1) { throw 'Expected the persisted property failure' }
cargo run --locked --offline -- fixed
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
```

Discovery intentionally exits one and writes `proptest-regressions/layout-rows.txt`. Replay intentionally exits one using the same file with zero fresh cases. The fixed process checks that its property ran from that file and passes without adding a seed. The two failing phases exercise the actual property runner. Their nonzero exits are expected.

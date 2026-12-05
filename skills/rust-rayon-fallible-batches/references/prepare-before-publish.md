# Prepare in parallel, then publish

A batch starts with a visible sink containing `[7]`. The direct-writes version publishes `10` in a Rayon worker and then returns an error for row 2. The staged version collects the prepared values privately and leaves `[7]` visible on error.

The test uses `with_min_len` only for the direct-writes path. A single unsplit slice makes it deterministic that a valid row changes the sink before the first bad row. The staged path collects results from an indexed slice in input order and returns the first bad row when multiple rows are invalid.

Create a scratch directory with a `src` subdirectory. Save these blocks as `Cargo.toml` and `src/main.rs`.

```toml
[package]
name = "rayon-batch-example"
version = "0.1.0"
edition = "2021"

[dependencies]
rayon = "=1.12.0"
```

```rust
use rayon::prelude::*;
use std::sync::Mutex;

#[derive(Debug, PartialEq, Eq)]
struct InvalidRow(usize);

fn parse(index: usize, field: &str) -> Result<u32, InvalidRow> {
    field.parse().map_err(|_| InvalidRow(index + 1))
}

fn write_from_workers(rows: &[&str], published: &Mutex<Vec<u32>>) -> Result<(), InvalidRow> {
    rows.par_iter()
        .with_min_len(rows.len().max(1))
        .enumerate()
        .try_for_each(|(index, raw)| {
            let value = parse(index, raw)?;
            published.lock().unwrap().push(value);
            Ok(())
        })
}

fn prepare_then_publish(rows: &[&str], published: &mut Vec<u32>) -> Result<(), InvalidRow> {
    let staged: Vec<_> = rows
        .par_iter()
        .enumerate()
        .map(|(index, raw)| parse(index, raw))
        .collect();

    let ready: Vec<_> = staged.into_iter().collect::<Result<_, _>>()?;
    published.extend(ready);
    Ok(())
}

fn main() {
    let bad_rows = ["10", "invalid", "12", "also-invalid"];
    let original = vec![7];

    let direct_sink = Mutex::new(original.clone());
    assert_eq!(
        write_from_workers(&bad_rows, &direct_sink),
        Err(InvalidRow(2))
    );
    let partial = direct_sink.into_inner().unwrap();
    assert_eq!(partial, [7, 10]);

    let mut staged_sink = original.clone();
    assert_eq!(
        prepare_then_publish(&bad_rows, &mut staged_sink),
        Err(InvalidRow(2))
    );
    assert_eq!(staged_sink, original);
    let retained = staged_sink.clone();

    assert_eq!(
        prepare_then_publish(&["10", "12"], &mut staged_sink),
        Ok(())
    );
    assert_eq!(staged_sink, [7, 10, 12]);

    println!("direct_error={partial:?} staged_error={retained:?} staged_success={staged_sink:?}");
}
```

From the scratch directory, run the following commands. Omit `--offline` if the pinned package and its dependencies need to be fetched.

```text
cargo generate-lockfile --offline
cargo run --locked --offline
```

The executable exits successfully after assertions check the error row and the exact sink state for each path. The output is `direct_error=[7, 10] staged_error=[7] staged_success=[7, 10, 12]`.

In a real importer, the final step must use a commit operation appropriate for the destination. The in-memory vector verifies the preparation boundary. Commit and publication failures at an external destination need separate tests.

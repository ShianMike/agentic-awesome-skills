# Remove a workflow stage without reordering

Run in an empty Cargo project. The workflow has four stages in presentation order. Removing `review` from the middle leaves the same mappings by either removal path, and the fixture compares their iteration sequences directly.

Save as `Cargo.toml`.

```toml
[package]
name = "indexmap-removal-order-example"
version = "0.1.0"
edition = "2021"

[dependencies]
indexmap = "=2.14.2"
```

Save as `src/main.rs`.

```rust
use indexmap::IndexMap;

fn stages() -> IndexMap<&'static str, u32> {
    IndexMap::from([("collect", 2), ("review", 3), ("format", 5), ("publish", 7)])
}

fn order<'key>(stages: &IndexMap<&'key str, u32>) -> Vec<&'key str> {
    stages.keys().copied().collect()
}

fn main() {
    let mut swapped = stages();
    assert_eq!(swapped.swap_remove("review"), Some(3));
    assert_eq!(order(&swapped), ["collect", "publish", "format"]);

    let mut shifted = stages();
    assert_eq!(shifted.get_index_of("format"), Some(2));
    assert_eq!(shifted.shift_remove("review"), Some(3));
    assert_eq!(shifted.get_index_of("format"), Some(1));
    assert_eq!(shifted.get("publish"), Some(&7));
    assert_eq!(swapped, shifted);

    let expected = ["collect", "format", "publish"];
    assert_eq!(order(&shifted), expected);
    assert_eq!(shifted.shift_remove("missing"), None);
    assert_eq!(shifted.insert("format", 11), Some(5));
    assert_eq!(order(&shifted), expected);
    assert_eq!(shifted.get("format"), Some(&11));
    assert_eq!(shifted.insert("review", 3), None);
    assert_eq!(order(&shifted), ["collect", "format", "publish", "review"]);

    let mut filtered = stages();
    filtered.retain(|stage, _| !matches!(*stage, "review" | "publish"));
    assert_eq!(order(&filtered), ["collect", "format"]);
    println!("Shifted removal and retain preserved the order of surviving stages");
}
```

Run `cargo run`. The swapped order is `collect, publish, format`. The shifted order is `collect, format, publish`. The removed stage is absent, `format` moves to index one, updating its value keeps its place, and reinserting `review` appends it. A separate batch filter keeps the remaining stages in their original relative order.

To reproduce the failed requirement, compare the first output sequence to `["collect", "format", "publish"]`. The order assertion fails even though the key-value mappings are equal.

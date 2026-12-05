# Check borrowed lookup and normalization

The fixture uses a job-count index with a case-insensitive ASCII label policy. The legacy key compares labels case-insensitively and returns the original spelling through `Borrow<str>`. The first test captures the resulting mismatch. The second keeps a single canonical representation for inserts and borrowed queries.

Save as `main.rs` in a scratch directory.

```rust
use std::{
    borrow::Borrow,
    collections::HashMap,
    hash::{Hash, Hasher},
};

#[derive(Debug)]
struct LegacyLabel(String);

impl PartialEq for LegacyLabel {
    fn eq(&self, other: &Self) -> bool {
        self.0.eq_ignore_ascii_case(&other.0)
    }
}

impl Eq for LegacyLabel {}

impl Hash for LegacyLabel {
    fn hash<H: Hasher>(&self, state: &mut H) {
        self.0.to_ascii_lowercase().hash(state);
    }
}

impl Borrow<str> for LegacyLabel {
    fn borrow(&self) -> &str {
        &self.0
    }
}

#[test]
fn inconsistent_borrow_misses_a_label_the_owned_key_finds() {
    let stored = LegacyLabel(String::from("Nightly"));
    let query = LegacyLabel(String::from("NIGHTLY"));
    assert_eq!(stored, query);
    assert_ne!(
        Borrow::<str>::borrow(&stored),
        Borrow::<str>::borrow(&query)
    );

    let counts = HashMap::from([(stored, 7_u32)]);
    assert_eq!(counts.get(&query), Some(&7));
    assert_eq!(counts.get("nightly"), None);
}

fn canonical_label(raw: &str) -> String {
    raw.to_ascii_lowercase()
}

fn set_count(counts: &mut HashMap<String, u32>, raw: &str, count: u32) -> Option<u32> {
    counts.insert(canonical_label(raw), count)
}

fn count_for(counts: &HashMap<String, u32>, raw: &str) -> Option<u32> {
    counts.get(canonical_label(raw).as_str()).copied()
}

#[test]
fn canonical_labels_support_updates_and_borrowed_queries() {
    let mut counts = HashMap::new();
    assert_eq!(set_count(&mut counts, "Nightly", 7), None);
    assert_eq!(set_count(&mut counts, "Daily", 3), None);
    assert_eq!(count_for(&counts, "nightly"), Some(7));
    assert_eq!(count_for(&counts, "NIGHTLY"), Some(7));

    assert_eq!(set_count(&mut counts, "NIGHTLY", 9), Some(7));
    assert_eq!(counts.len(), 2);
    assert_eq!(count_for(&counts, "Nightly"), Some(9));
    assert_eq!(count_for(&counts, "DAILY"), Some(3));
    assert_eq!(count_for(&counts, "Weekly"), None);
}
```

Run from Windows PowerShell.

```powershell
rustc --edition 2021 --test main.rs -o borrowed-key-tests.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\borrowed-key-tests.exe
```

Both tests should pass. In the first, the owned query finds count `7` and the borrowed query returns `None`. Change the last assertion in that test to `Some(&7)` to see the application expectation fail. The fixed index finds both spellings, updates the same entry, and keeps a different label and a missing label distinct.

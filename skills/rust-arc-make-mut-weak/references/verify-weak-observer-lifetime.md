# Verify weak handles across an Arc update

Run these tests in an empty scratch directory. Revision `1` represents a published value. First check what a weak observer sees after a clone-on-write update. Then verify an update that keeps the same allocation when the observer's contract is to read the current revision.

Save as `main.rs`.

```rust
use std::sync::{Arc, RwLock};

#[test]
fn sole_owner_mutation_expires_the_published_weak_handle() {
    let mut current = Arc::new(1_u32);
    let observer = Arc::downgrade(&current);
    assert_eq!(observer.upgrade().as_deref(), Some(&1));
    assert!(Arc::get_mut(&mut current).is_none());

    *Arc::make_mut(&mut current) = 2;

    assert_eq!(*current, 2);
    assert!(observer.upgrade().is_none());
}

#[test]
fn retained_snapshot_keeps_the_old_weak_handle_live() {
    let mut current = Arc::new(1_u32);
    let snapshot = Arc::clone(&current);
    let observer = Arc::downgrade(&current);

    *Arc::make_mut(&mut current) = 2;

    let old = observer.upgrade().unwrap();
    assert_eq!((*old, *current), (1, 2));
    assert!(Arc::ptr_eq(&old, &snapshot));
    assert!(!Arc::ptr_eq(&old, &current));
    drop(old);
    drop(snapshot);
    assert!(observer.upgrade().is_none());
}

#[test]
fn stable_shared_allocation_keeps_the_live_observer_current() {
    let current = Arc::new(RwLock::new(1_u32));
    let observer = Arc::downgrade(&current);
    assert_eq!(*observer.upgrade().unwrap().read().unwrap(), 1);

    *current.write().unwrap() = 2;

    let live = observer.upgrade().unwrap();
    assert!(Arc::ptr_eq(&live, &current));
    assert_eq!(*live.read().unwrap(), 2);
    drop(live);
    drop(current);
    assert!(observer.upgrade().is_none());
}
```

Run on Windows PowerShell.

```powershell
rustc --edition 2021 --test main.rs -o arc-weak-tests.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\arc-weak-tests.exe
```

The first test reproduces the lifetime failure for a live observer, because the published weak handle becomes empty even though the writer holds revision `2`. Changing its last assertion to `assert_eq!(observer.upgrade().as_deref(), Some(&2));` reproduces the failed live-observer expectation. The second test checks the old generation while a strong owner keeps it alive. The final test verifies the same allocation exposes revision `2` and that the weak handle expires after its last owner drops.

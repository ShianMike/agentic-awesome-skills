# Clone a generic shared handle

This fixture uses `Arc<T>` in a reusable wrapper. The concrete work item lacks `Clone`. The second test uses an unsized payload behind the same wrapper.

Save this file as `main.rs` in a scratch directory.

```rust
use std::{fmt::Display, sync::Arc};

struct SharedHandle<T: ?Sized>(Arc<T>);

impl<T: ?Sized> Clone for SharedHandle<T> {
    fn clone(&self) -> Self {
        Self(Arc::clone(&self.0))
    }
}

struct WorkItem {
    id: u32,
}

#[test]
fn clones_a_handle_to_a_payload_without_clone() {
    let original = SharedHandle(Arc::new(WorkItem { id: 42 }));
    let duplicate: SharedHandle<WorkItem> = original.clone();

    assert!(Arc::ptr_eq(&original.0, &duplicate.0));
    assert_eq!(duplicate.0.id, 42);
}

#[test]
fn clones_a_handle_to_a_trait_object() {
    let payload: Arc<dyn Display> = Arc::new(42_u32);
    let original = SharedHandle(payload);
    let duplicate: SharedHandle<dyn Display> = original.clone();

    assert!(Arc::ptr_eq(&original.0, &duplicate.0));
    assert_eq!(duplicate.0.to_string(), "42");
}
```

Run from Windows PowerShell.

```powershell
rustc --edition 2021 --test main.rs -o clone-bounds-tests.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\clone-bounds-tests.exe
```

Both tests should pass. Each clone must have the owned `SharedHandle` type and point to the allocation of its original. The display result and work item ID also survive the clone.

To reproduce the failure, remove the manual `impl Clone` and place `#[derive(Clone)]` above `SharedHandle`. Re-run the compile command. Rust 1.99.1 reports `E0599` on both calls because the generated impl requires the respective payload to implement `Clone`. Restore the manual impl and rerun the two tests.

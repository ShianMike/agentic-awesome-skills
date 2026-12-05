# Restore a guarded invariant after mutex poisoning

Use an empty scratch directory and Rust 1.77 or later. The stock total must remain ten. A worker panics after debiting one bin and before crediting the other. The tests inspect the failed state, repair it from an independent known-good value, and verify refusal when that value is missing or invalid.

Save as `main.rs`.

```rust
use std::{sync::Mutex, thread};

const STOCK: u32 = 10;

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
struct Inventory {
    left: u32,
    right: u32,
}

impl Inventory {
    fn valid(self) -> bool {
        self.left.checked_add(self.right) == Some(STOCK)
    }
}

const COMMITTED: Inventory = Inventory { left: 4, right: 6 };

fn interrupt_transfer(inventory: &Mutex<Inventory>) {
    thread::scope(|scope| {
        let worker = scope.spawn(|| {
            let mut state = inventory.lock().unwrap();
            state.left -= 1;
            panic!("fixture panic before crediting the other bin");
        });
        assert!(worker.join().is_err());
    });
}

#[derive(Debug, PartialEq, Eq)]
struct NeedsRecovery;

fn read_or_restore(
    inventory: &Mutex<Inventory>,
    snapshot: Option<Inventory>,
) -> Result<Inventory, NeedsRecovery> {
    match inventory.lock() {
        Ok(guard) => Ok(*guard),
        Err(poisoned) => {
            let mut guard = poisoned.into_inner();
            let known_good = snapshot
                .filter(|state| state.valid())
                .ok_or(NeedsRecovery)?;
            *guard = known_good;
            inventory.clear_poison();
            Ok(*guard)
        }
    }
}

#[test]
fn taking_the_poisoned_guard_reveals_a_partial_transfer() {
    let inventory = Mutex::new(COMMITTED);
    interrupt_transfer(&inventory);
    {
        let guard = inventory.lock().unwrap_err().into_inner();
        assert_eq!(*guard, Inventory { left: 3, right: 6 });
        assert!(!guard.valid());
    }
    assert!(inventory.lock().is_err());
}

#[test]
fn restores_before_clearing_poison() {
    let inventory = Mutex::new(COMMITTED);
    assert_eq!(read_or_restore(&inventory, None), Ok(COMMITTED));
    interrupt_transfer(&inventory);
    assert_eq!(read_or_restore(&inventory, Some(COMMITTED)), Ok(COMMITTED));
    assert_eq!(*inventory.lock().unwrap(), COMMITTED);
}

#[test]
fn incomplete_recovery_keeps_the_mutex_poisoned() {
    let inventory = Mutex::new(COMMITTED);
    interrupt_transfer(&inventory);
    let invalid = Inventory { left: 4, right: 5 };
    assert_eq!(read_or_restore(&inventory, None), Err(NeedsRecovery));
    assert_eq!(
        read_or_restore(&inventory, Some(invalid)),
        Err(NeedsRecovery)
    );
    let guard = inventory.lock().unwrap_err().into_inner();
    assert_eq!(*guard, Inventory { left: 3, right: 6 });
}
```

Run from Windows PowerShell.

```powershell
rustc --edition 2021 --test main.rs -o mutex-recovery-tests.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\mutex-recovery-tests.exe
```

All three tests should pass. The first observes nine units through the poisoned guard. To reproduce the failed expectation, change that test to assert `guard.valid()`. The restored case returns the original ten units on a normal later lock. The refusal case keeps the poisoned value available for explicit recovery.

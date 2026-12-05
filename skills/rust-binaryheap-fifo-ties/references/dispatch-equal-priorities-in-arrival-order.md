# Dispatch equal priorities in arrival order

The queue treats smaller priority numbers as more urgent. For equal priorities, it dispatches the earliest added job first. The tests ran on Windows with Rust 1.99.1 and use the standard library.

## Create a scratch fixture

Save this block as `main.rs`.

```rust
use std::cmp::Reverse;
use std::collections::BinaryHeap;

fn dispatch(pending: &[(u8, &'static str)]) -> Vec<&'static str> {
    let mut ready = BinaryHeap::new();
    for (arrival, (priority, job)) in pending.iter().copied().enumerate() {
        ready.push((Reverse((priority, arrival)), job));
    }
    std::iter::from_fn(|| ready.pop().map(|(_, job)| job)).collect()
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn uses_arrival_order_within_each_priority() {
        let pending = [
            (2, "summary"),
            (1, "zip"),
            (1, "archive"),
            (2, "report"),
            (0, "health"),
            (1, "daily"),
        ];
        assert_eq!(
            dispatch(&pending),
            ["health", "zip", "archive", "daily", "summary", "report"]
        );
    }

    #[test]
    fn handles_empty_input_and_distinct_priorities() {
        assert!(dispatch(&[]).is_empty());
        assert_eq!(
            dispatch(&[(8, "bulk"), (1, "interactive")]),
            ["interactive", "bulk"]
        );
    }
}
```

## Reproduce payload-based ties

In a scratch copy, replace the loop in `dispatch` so the entry compares both reversed priority and job label.

```diff
-    for (arrival, (priority, job)) in pending.iter().copied().enumerate() {
-        ready.push((Reverse((priority, arrival)), job));
-    }
+    for &(priority, job) in pending {
+        ready.push((Reverse(priority), job));
+    }
```

Compile and run from the scratch directory.

```powershell
rustc --edition 2021 --test .\main.rs -o .\fixture.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\fixture.exe
```

One test passed and the tie-order test failed with exit code 101. Among the priority-one jobs, `daily` came out before the earlier `archive`.

## Reproduce a newest-first sequence

Try this replacement for the same loop.

```diff
-    for (arrival, (priority, job)) in pending.iter().copied().enumerate() {
-        ready.push((Reverse((priority, arrival)), job));
-    }
+    for (arrival, (priority, job)) in pending.iter().copied().enumerate() {
+        ready.push(((Reverse(priority), arrival), job));
+    }
```

Rebuild and rerun. The result still failed with exit code 101 because the priority-one jobs came out as `daily`, `archive`, `zip`.

## Verify the complete key

Restore the original Rust block, rebuild, and rerun. Both tests passed. The heap selected `health` first, followed by `zip`, `archive`, `daily`, `summary`, and `report`. Empty input and distinct priorities also passed.

This fixture checks the pop sequence for a fixed batch. It leaves concurrent insertion, job completion order, and changes to a pending job's priority outside the test.

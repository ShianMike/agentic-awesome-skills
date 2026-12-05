# Prepare both updates before writing to a Rust HashMap

Use an empty scratch directory. A synthetic stock transfer needs two existing bins and arithmetic that fits each stored count. The old code decrements first. The corrected code borrows both values, prepares both results, and then writes them.

Save as `main.rs`.

```rust
use std::collections::HashMap;

type Stock = HashMap<String, u32>;

#[derive(Debug, PartialEq, Eq)]
enum MoveError {
    SameBin,
    MissingBin,
    Insufficient,
    Overflow,
}

fn stock() -> Stock {
    HashMap::from([("west".to_owned(), 8), ("east".to_owned(), 3)])
}

fn move_sequentially(stock: &mut Stock, from: &str, to: &str, count: u32) -> Result<(), MoveError> {
    let source = stock.get_mut(from).ok_or(MoveError::MissingBin)?;
    *source = source.checked_sub(count).ok_or(MoveError::Insufficient)?;
    let target = stock.get_mut(to).ok_or(MoveError::MissingBin)?;
    *target = target.checked_add(count).ok_or(MoveError::Overflow)?;
    Ok(())
}

fn transfer(stock: &mut Stock, from: &str, to: &str, count: u32) -> Result<(), MoveError> {
    if from == to {
        return Err(MoveError::SameBin);
    }
    let [Some(source), Some(target)] = stock.get_disjoint_mut([from, to]) else {
        return Err(MoveError::MissingBin);
    };

    let source_after = source.checked_sub(count).ok_or(MoveError::Insufficient)?;
    let target_after = target.checked_add(count).ok_or(MoveError::Overflow)?;
    *source = source_after;
    *target = target_after;
    Ok(())
}

fn main() {
    let mut legacy = stock();
    assert_eq!(
        move_sequentially(&mut legacy, "west", "missing", 2),
        Err(MoveError::MissingBin)
    );
    assert_eq!(legacy["west"], 6);

    let mut bins = stock();
    assert_eq!(transfer(&mut bins, "west", "east", 2), Ok(()));
    assert_eq!((bins["west"], bins["east"]), (6, 5));

    let before = bins.clone();
    for (from, to, count, error) in [
        ("west", "west", 1, MoveError::SameBin),
        ("west", "missing", 2, MoveError::MissingBin),
        ("missing", "east", 2, MoveError::MissingBin),
        ("west", "east", 7, MoveError::Insufficient),
    ] {
        assert_eq!(transfer(&mut bins, from, to, count), Err(error));
        assert_eq!(bins, before);
    }

    bins.insert("east".into(), u32::MAX);
    let before = bins.clone();
    assert_eq!(
        transfer(&mut bins, "west", "east", 1),
        Err(MoveError::Overflow)
    );
    assert_eq!(bins, before);
    println!("The checked two-key transfer preserved every entry on rejected operations");
}
```

Run from Windows PowerShell.

```powershell
rustc --edition 2021 main.rs -o disjoint-updates.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\disjoint-updates.exe
```

The legacy error leaves the source at six instead of eight. The corrected normal transfer reaches six and five. Its rejected same-bin, missing-bin, insufficient-stock, and overflow operations leave their inputs unchanged.

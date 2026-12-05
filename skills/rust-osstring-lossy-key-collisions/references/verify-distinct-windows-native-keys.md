# Verify distinct Windows native string keys

Use a scratch directory on Windows. Build three synthetic names with the same prefix and suffix. Their middle code units are two different unpaired surrogates and the Unicode replacement character. The fixture checks the complete native representation, the lossy labels, and the stored values. It operates on strings in memory.

Save as `main.rs`.

```rust
use std::{
    collections::HashMap,
    ffi::OsString,
    os::windows::ffi::{OsStrExt, OsStringExt},
};

fn label(middle: u16) -> Vec<u16> {
    "report-"
        .encode_utf16()
        .chain([middle])
        .chain(".txt".encode_utf16())
        .collect()
}

fn labels() -> [OsString; 3] {
    [0xD800, 0xD801, 0xFFFD].map(|middle| OsString::from_wide(&label(middle)))
}

fn lossy_counts(names: &[OsString]) -> HashMap<String, u32> {
    names
        .iter()
        .zip([11, 17, 23])
        .map(|(name, count)| (name.to_string_lossy().into_owned(), count))
        .collect()
}

fn main() {
    let names = labels();
    for (name, middle) in names.iter().zip([0xD800, 0xD801, 0xFFFD]) {
        let wide: Vec<_> = name.encode_wide().collect();
        assert_eq!(wide, label(middle));
        assert_eq!(*name, OsString::from_wide(&wide));
        assert_eq!(name.to_string_lossy(), "report-\u{fffd}.txt");
    }
    assert!(names[0].to_str().is_none());
    assert!(names[1].to_str().is_none());
    assert_eq!(names[2].to_str(), Some("report-\u{fffd}.txt"));

    let lossy = lossy_counts(&names);
    assert_eq!(lossy.len(), 1);
    assert_eq!(lossy.get("report-\u{fffd}.txt"), Some(&23));

    let mut native: HashMap<OsString, u32> = labels().into_iter().zip([11, 17, 23]).collect();
    assert_eq!(native.len(), 3);
    for (name, expected) in names.iter().zip([11, 17, 23]) {
        assert_eq!(native.get(name.as_os_str()), Some(&expected));
    }
    *native.get_mut(names[1].as_os_str()).unwrap() = 29;
    assert_eq!(native.get(names[0].as_os_str()), Some(&11));
    assert_eq!(native.get(names[1].as_os_str()), Some(&29));
    assert_eq!(native.get(names[2].as_os_str()), Some(&23));

    println!("Three exact Windows names survive lookup and update despite one display label");
}
```

Run from Windows PowerShell.

```powershell
rustc --edition 2021 main.rs -o native-string-keys.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\native-string-keys.exe
```

The lossy map has one entry and the last value replaces the earlier values. The native map has three entries. Looking them up using borrowed `OsStr` values returns the expected count, and updating one preserves the other two counts. To reproduce the lost-entry assertion, change the expected lossy map length from one to three.

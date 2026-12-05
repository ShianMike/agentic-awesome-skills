# Keep the first data record after a prefix

Use an empty scratch directory. The input begins with two metadata lines and then has data. A metadata-looking line later belongs to the body because the leading block has already ended.

Save as `main.rs`.

```rust
const INPUT: &str = "# format=1\n# source=test\njobs=7\n# later line\nmetrics=5";
const PREFIX: [&str; 2] = ["# format=1", "# source=test"];
const BODY: [&str; 3] = ["jobs=7", "# later line", "metrics=5"];

fn split_legacy(input: &str) -> (Vec<&str>, Vec<&str>) {
    let mut lines = input.lines();
    let metadata = lines
        .by_ref()
        .take_while(|line| line.starts_with("# "))
        .collect();
    (metadata, lines.collect())
}

fn split_prefix(input: &str) -> (Vec<&str>, Vec<&str>) {
    let mut lines = input.lines().peekable();
    let mut metadata = Vec::new();
    while let Some(line) = lines.next_if(|line| line.starts_with("# ")) {
        metadata.push(line);
    }
    (metadata, lines.collect())
}

#[test]
fn first_data_record_belongs_to_the_body() {
    let (legacy_prefix, legacy_body) = split_legacy(INPUT);
    assert_eq!(legacy_prefix, PREFIX);
    assert_eq!(legacy_body, ["# later line", "metrics=5"]);

    let (prefix, body) = split_prefix(INPUT);
    assert_eq!(prefix, PREFIX);
    assert_eq!(body, BODY);
}

#[test]
fn records_at_the_start_make_an_empty_prefix() {
    let (prefix, body) = split_prefix("jobs=7\n# later line\nmetrics=5");
    assert!(prefix.is_empty());
    assert_eq!(body, BODY);
}

#[test]
fn all_prefix_records_make_an_empty_body() {
    let (prefix, body) = split_prefix("# format=1\n# source=test");
    assert_eq!(prefix, PREFIX);
    assert!(body.is_empty());
}

#[test]
fn empty_input_produces_two_empty_sequences() {
    let (prefix, body) = split_prefix("");
    assert!(prefix.is_empty());
    assert!(body.is_empty());
}
```

Run from Windows PowerShell.

```powershell
rustc --edition 2021 --test main.rs -o iterator-boundary-tests.exe
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
.\iterator-boundary-tests.exe
```

All four tests should pass. The legacy split returns the right metadata and drops `jobs=7` during the transition. Comparing its body directly with `BODY` reproduces the failed expectation. The corrected split preserves every body record, including the metadata-looking line that appears later.

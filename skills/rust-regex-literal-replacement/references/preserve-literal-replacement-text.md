# Preserve literal replacement text

Run this example in a scratch Cargo project. The pattern matches placeholders and captures their names. The configured replacement contains both named and numbered references, a doubled dollar sign, and an unknown reference. The original string replacement interprets all four. The fixed literal path inserts their characters as supplied.

Save as `Cargo.toml`.

```toml
[package]
name = "regex-literal-replacement-example"
version = "0.1.0"
edition = "2021"

[dependencies]
regex = "=1.13.2"
```

Save as `src/main.rs`.

```rust
use regex::{NoExpand, Regex};

const INPUT: &str = "first={{story}} second={{draft}}";
const LITERAL: &str = "$1/${name}/$$/$missing";
const EXPECTED: &str = "first=$1/${name}/$$/$missing second=$1/${name}/$$/$missing";

fn main() -> Result<(), regex::Error> {
    let matcher = Regex::new(r"\{\{(?P<name>[a-z]+)\}\}")?;
    let replacement = String::from(LITERAL);

    let expanded = matcher.replace_all(INPUT, replacement.as_str());
    assert_eq!(expanded, "first=story/story/$/ second=draft/draft/$/");

    let literal = matcher.replace_all(INPUT, NoExpand(replacement.as_str()));
    assert_eq!(literal, EXPECTED);
    let first_only = matcher.replace(INPUT, NoExpand(replacement.as_str()));
    assert_eq!(first_only, "first=$1/${name}/$$/$missing second={{draft}}");
    assert_eq!(matcher.replace_all("plain", NoExpand(LITERAL)), "plain");

    let template = matcher.replace_all(INPUT, "${name}_item");
    assert_eq!(template, "first=story_item second=draft_item");
    println!("Literal replacement kept the dollar sequences and the template still used captures");
    Ok(())
}
```

Run `cargo run`. The first replacement expands both matched names and removes the unknown reference. `NoExpand` keeps the full supplied value in both positions. The next checks cover first-match replacement and an input with no placeholders. The explicit template still expands the names with the intended suffix.

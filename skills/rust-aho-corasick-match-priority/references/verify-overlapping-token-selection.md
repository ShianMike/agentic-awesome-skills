# Verify overlapping token selection

Use an empty Cargo project. The token list includes `load`, `load_status`, and `ad`. The application chooses the longest token at its first matching start. Each assertion checks a pattern ID and byte range in the corresponding input.

Save as `Cargo.toml`.

```toml
[package]
name = "aho-corasick-match-priority-example"
version = "0.1.0"
edition = "2021"

[dependencies]
aho-corasick = "=1.1.5"
```

Save as `src/main.rs`.

```rust
use aho_corasick::{AhoCorasick, MatchKind};

const TOKENS: [&str; 3] = ["load", "load_status", "ad"];
const LINE: &str = "row:load_status";

fn matcher(kind: MatchKind, tokens: &[&str]) -> AhoCorasick {
    AhoCorasick::builder()
        .match_kind(kind)
        .build(tokens)
        .unwrap()
}

fn span(found: aho_corasick::Match) -> (usize, usize, usize) {
    (found.pattern().as_usize(), found.start(), found.end())
}

fn first_match(search: &AhoCorasick, input: &str) -> (usize, usize, usize) {
    span(search.find(input).unwrap())
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let standard = matcher(MatchKind::Standard, &TOKENS);
    assert_eq!(first_match(&standard, LINE), (0, 4, 8));

    let priority = matcher(MatchKind::LeftmostFirst, &TOKENS);
    assert_eq!(first_match(&priority, LINE), (0, 4, 8));
    let reversed = matcher(MatchKind::LeftmostFirst, &["load_status", "load", "ad"]);
    assert_eq!(first_match(&reversed, LINE), (0, 4, 15));

    let longest = matcher(MatchKind::LeftmostLongest, &TOKENS);
    let selected = longest.find(LINE).unwrap();
    assert_eq!(span(selected), (1, 4, 15));
    assert_eq!(&LINE[selected.start()..selected.end()], "load_status");
    assert!(longest.find("row:empty").is_none());
    assert_eq!(first_match(&longest, "é:load_status"), (1, 3, 14));

    let mut overlapping: Vec<_> = standard
        .try_find_overlapping_iter(LINE)?
        .map(span)
        .collect();
    overlapping.sort_unstable();
    assert_eq!(overlapping, [(0, 4, 8), (1, 4, 15), (2, 6, 8)]);
    let streamed = standard
        .try_stream_find_iter(LINE.as_bytes())?
        .collect::<Result<Vec<_>, _>>()?;
    assert_eq!(
        streamed.into_iter().map(span).collect::<Vec<_>>(),
        [(0, 4, 8)]
    );
    assert!(longest.try_find_overlapping_iter(LINE).is_err());
    assert!(longest.try_stream_find_iter(LINE.as_bytes()).is_err());

    println!(
        "Leftmost-longest kept the full token, and standard mode handled overlap and streaming"
    );
    Ok(())
}
```

Run `cargo run`. Standard and the original leftmost-first list return `load`. Moving the long token to the start of the list changes the leftmost-first result. Leftmost-longest selects `load_status` with the original list. The UTF-8 fixture has a two-byte prefix character and checks byte offsets. Standard mode exposes all overlapping matches and supports streaming. The fallible leftmost-longest searches report an error for those two modes.

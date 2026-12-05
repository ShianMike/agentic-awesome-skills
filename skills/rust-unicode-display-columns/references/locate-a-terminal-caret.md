# Locate a terminal caret

The fixture uses a single line containing an ASCII letter, a tab, a wide ideograph, a decomposed accented letter, and a joined emoji before the marker `X`. Four-column tab stops are measured from column zero.

The parser coordinate for `X` is byte 19. The preceding text contains eight Unicode scalars. Its width with the fixture's tab policy is nine display columns. A separate assertion checks that the emoji's scalar widths sum to four while the string width is two.

Create a scratch directory with a `src` subdirectory. Save both blocks as `Cargo.toml` and `src/main.rs`.

```toml
[package]
name = "unicode-display-columns-example"
version = "0.1.0"
edition = "2021"

[dependencies]
unicode-segmentation = "=1.13.3"
unicode-width = "=0.2.3"
```

```rust
use unicode_segmentation::UnicodeSegmentation;
use unicode_width::{UnicodeWidthChar, UnicodeWidthStr};

const LINE: &str = "a\t\u{754c}e\u{301}\u{1f469}\u{200d}\u{1f4bb}X";
const TAB_STOP: usize = 4;

#[derive(Debug, PartialEq, Eq)]
enum PositionError {
    InvalidByteOffset,
    InsideGrapheme,
}

fn display_column(line: &str, offset: usize) -> Result<usize, PositionError> {
    let prefix = line.get(..offset).ok_or(PositionError::InvalidByteOffset)?;
    if offset != line.len()
        && !line
            .grapheme_indices(true)
            .any(|(index, _)| index == offset)
    {
        return Err(PositionError::InsideGrapheme);
    }

    let mut runs = prefix.split('\t');
    let mut column = runs.next().unwrap_or_default().width();
    for run in runs {
        column += TAB_STOP - column % TAB_STOP;
        column += run.width();
    }
    Ok(column)
}

fn main() {
    let marker = LINE.find('X').unwrap();
    let scalars = LINE[..marker].chars().count();
    let column = display_column(LINE, marker).unwrap();
    assert_eq!((marker, scalars, column), (19, 8, 9));

    let emoji = "\u{1f469}\u{200d}\u{1f4bb}";
    let summed: usize = emoji.chars().filter_map(UnicodeWidthChar::width).sum();
    assert_eq!((summed, emoji.width()), (4, 2));

    assert_eq!(display_column(LINE, 0), Ok(0));
    assert_eq!(display_column(LINE, LINE.len()), Ok(10));
    assert_eq!(
        display_column(LINE, 3),
        Err(PositionError::InvalidByteOffset)
    );
    assert_eq!(display_column(LINE, 6), Err(PositionError::InsideGrapheme));
    assert_eq!(display_column(LINE, 15), Err(PositionError::InsideGrapheme));

    let wide_then_tab = "\u{754c}\u{754c}\tX";
    assert_eq!(display_column(wide_then_tab, 7), Ok(8));
    println!(
        "byte={marker} scalars={scalars} column={column} emoji_width={}",
        emoji.width()
    );
}
```

Run the following from the scratch directory. Omit `--offline` if the pinned dependencies need to be fetched.

```text
cargo generate-lockfile --offline
cargo run --locked --offline
```

The exact assertions check start and end columns, offsets within a UTF-8 scalar and within graphemes, and a tab after two wide characters. A successful run prints `byte=19 scalars=8 column=9 emoji_width=2`.

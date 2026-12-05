---
name: rust-file-truncation-cursor
description: Repair Rust file rewrites that leave a gap after truncation. Verify the retained cursor, seek to the intended offset, and check the reopened bytes.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-03"
author: ShianMike
tags: [rust, filesystem, truncate, seek, write]
---

# Rust file truncation and cursor position

## When to Use

- A Rust file rewrite inserts zero bytes after trimming an incomplete record.
- A writer calls `File::set_len` and continues writing through the same handle.
- A recovery path expects to keep a verified file prefix and append a replacement record.

## Prerequisites

- Find the file open mode, the handle used for truncation and writing, and any buffering around that handle.
- Identify how the valid prefix endpoint is computed and the write offset expected after repair.
- Use a disposable fixture with distinct bytes before and after the target boundary.

## 1. Inspect file length and cursor separately

1. Record `metadata().len()` and the handle's `stream_position()` before and after `set_len`.
2. `set_len` changes the length and leaves the cursor where it was. A handle that was at the old end can now point past the new end.
3. Find the first subsequent write. A positional write or append-mode handle can follow different rules from the ordinary write handle in this example.
4. Check for cloned handles and concurrent readers or writers. `File::try_clone` shares the underlying handle, so another seek or I/O operation can affect the apparent position.

## 2. Reestablish the intended offset before writing

- Choose the new offset from the verified file layout. After trimming a damaged tail, seek to the retained prefix length before writing the replacement.
- Keep truncation, seeking, and writing under the same owner while establishing this invariant. Handle errors at each step because truncation can succeed before the replacement fails.
- Resolve buffered I/O before using the underlying file for direct changes. Coordinate buffer flushing, position, and truncation at one boundary.
- If readers must see a complete old or new file during recovery, use the repository's replacement or journaling contract. A series of writes to the same file can expose partial state.

## 3. Reopen the file and check the bytes

1. Start with a known valid prefix and an unfinished tail. Verify both cursor and length after cutting the tail.
2. Compare the reopened file with the exact expected bytes. Include a length assertion or diagnostic that can expose an inserted gap.
3. Run the same fixture with the seek in place. Confirm that the new record starts at the retained prefix and no gap appears.
4. Test permission errors, partial recovery, and concurrent ownership through the actual file-writing entry point when they affect the caller's guarantees.

## Example

[Rewrite after a truncated tail](references/rewrite-after-a-truncated-tail.md) demonstrates a write continuing at byte 17 after truncation to byte 7. Seeking to byte 7 before the write preserves the intended layout.

## Limitations

- The fixture covers an ordinary Windows file and one writer. Filesystem allocation, platform-specific seek behavior, and special handles need separate checks.
- It verifies reopened bytes during normal execution. Crash durability and recovery after a failed replacement require their own tests.
- Append mode and buffered readers or writers have additional position rules. Trace the actual handle.

## Safety and Side Effects

The example opens a new scratch file with `create_new(true)` and leaves it for inspection. Truncating an existing file discards bytes. Use a verified boundary and the caller's recovery process before changing user data.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md) covers general Rust engineering workflows.
- [Rust File::set_len](https://doc.rust-lang.org/std/fs/struct.File.html#method.set_len) documents the cursor contract.
- [Rust File::try_clone](https://doc.rust-lang.org/std/fs/struct.File.html#method.try_clone) and [Rust Seek](https://doc.rust-lang.org/std/io/trait.Seek.html) describe shared handles and seeking.

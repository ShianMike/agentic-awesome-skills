---
name: rust-tempfile-windows-retry
description: Retry Rust tempfile persistence when a Windows reader blocks replacement. Preserve the existing file and recover the staged bytes from PersistError.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, windows, tempfile, atomic-save, filesystem]
---

# Rust tempfile Windows Retry

## When to Use

- A Rust application stages an atomic file replacement and Windows reports access denied or a sharing violation.
- A retry recreates the staged payload even though `NamedTempFile::persist` returned the original temporary file.
- A file update must leave its previous contents readable while an open handle blocks publication.

## Prerequisites

- A Windows Rust/Cargo toolchain and the repository's resolved `tempfile` version.
- A disposable existing file in an application-controlled directory.
- The writer's overwrite, durability, and retry requirements.

## 1. Inspect the failed replacement

- Capture the target path and the underlying `io::Error`, including `raw_os_error()` when available.
- Inspect open destination handles the application owns. On Windows, a handle opened without `FILE_SHARE_DELETE` can prevent replacement while the handle is alive.
- Verify other possible causes such as permissions, an unexpected target type, or a filesystem boundary. Treat the error code in combination with filesystem and handle evidence.
- Reproduce with a held handle in a scratch directory. Check that the destination still contains the earlier bytes after the failure.

## 2. Keep the prepared content available

- Create the named temporary file in the intended destination's directory. This keeps the staged file on the same filesystem and under the application's normal directory permissions.
- Complete serialization and flush a buffered writer before publication. Sync the staged file if required by the application's durability contract.
- Call `NamedTempFile::persist` for replacement. On failure retain `PersistError.file` and inspect `PersistError.error`.
- Resolve the confirmed blockage before retrying with the returned file. For a worker that can wait, use its existing bounded retry or recovery mechanism.
- Preserve the previous destination throughout retries. Report permanent failures with enough context for the caller to act and follow the application's retention rules for staged data.

## 3. Verify the retry at the same destination

- Read both files after the failed attempt. Assert that the destination has the old content and the staging path has the complete new payload.
- Release the blocking handle in the controlled fixture and persist the returned file. Assert the destination has the new bytes and the old staging path is absent.
- Test concurrent writers and the reader's view separately when the application requires conflict detection or concurrency guarantees.
- Verify crash durability against the platform and filesystem requirements. Synchronize the required file and directory state independently of persistence.

## Example

Run [Retry a blocked Windows replacement](references/retry-blocked-file-replacement.md). It holds one read handle, preserves both byte sequences on failure, and retries the returned file after closing that handle.

## Limitations

- The fixture targets local Windows file replacement with one application-owned reader. Other access failures, network filesystems, and concurrent publishers require their own validation.
- A successful replacement establishes the visible file content in the fixture. Power-loss recovery and directory metadata durability need separate tests.

## Safety and Side Effects

- Run the example in a scratch Cargo project. The fixture creates and replaces a disposable file in its own temporary subdirectory.
- A real replacement overwrites the target. Verify the intended path, writer ownership, and policy before retrying a live file.

## Related Skills and Documentation

- [Robius state management](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/robius-state-management/SKILL.md) for normal same-directory atomic saves.
- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [tempfile NamedTempFile::persist](https://docs.rs/tempfile/3.27.0/tempfile/struct.NamedTempFile.html#method.persist)
- [tempfile PersistError](https://docs.rs/tempfile/3.27.0/tempfile/struct.PersistError.html)
- [Rust Windows OpenOptionsExt share_mode](https://doc.rust-lang.org/std/os/windows/fs/trait.OpenOptionsExt.html#tymethod.share_mode)
- [Windows CreateFileW sharing flags](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilew)

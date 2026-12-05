---
name: rust-toml-edit-preserve-comments
description: Preserve comments and spacing when Rust tools update existing TOML values. Use toml_edit to keep value decoration and verify the serialized diff.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, toml, toml-edit, configuration]
---

# Rust TOML Edit Preserve Comments

## When to Use

- A Rust configuration migration should change one value in a human-maintained TOML file.
- A `toml_edit` replacement loses a trailing comment or spacing around the value.
- A patch must preserve unknown keys and avoid creating a missing table by accident.

## Prerequisites

- The original TOML text and the supported representations of the target setting.
- The project's resolved `toml_edit` version with document parsing and display enabled.
- A fixture with comments, unusual whitespace, and unrelated keys.

## 1. Locate the existing item without inserting

- Parse the source into `DocumentMut` and retain the original text for comparison.
- Use lookup methods such as `get_mut` and `Item::as_table_like_mut` when the workflow supports both regular and inline tables.
- Validate the target value's type before editing. Follow the caller's contract for missing, wrong-type, and unchanged values.
- Keep config parsing errors distinct from missing or incompatible settings.

## 2. Transfer decoration to the replacement

- Build the new typed `Value` and copy `current.decor()` to its `decor_mut()` before exchanging the existing value.
- Update the value in place to keep the existing key and its decoration. Assigning a new undecorated item can lose spaces and inline comments around its value.
- A changed value can use a different literal representation. Decide how the project handles numeric bases, quoting, and other lexical choices when they are important.
- If the operation leaves the logical value unchanged, preserve the original text to retain its original spelling and layout.

## 3. Check the document before writing

- Reparse the edited document and assert the target now has the intended type and value.
- Compare the serialized output with the original fixture. Include inline comments, surrounding spacing, and unrelated keys in the assertion.
- Test every table shape the workflow claims to support. Verify a missing or malformed target is handled according to the editing contract.
- Write the candidate only after validation. Reuse the application's existing file replacement and writer coordination.

## Example

Run [Update one value with its comment](references/update-one-value-with-its-comment.md). It compares a direct assignment with an in-place replacement that retains the value's decoration.

## Limitations

- The fixture edits integers in regular and inline tables. Arrays, dotted-key ordering, nondefault line endings, and lexical style changes need their own checks.
- The example validates serialized text in memory. The caller owns file durability and concurrent-edit behavior.

## Safety and Side Effects

- Run in a scratch Cargo project. The example uses synthetic text and writes local build artifacts.
- Applying the workflow can rewrite user configuration. Verify the resulting diff and validate the configuration schema before saving.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Rust systems programming project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [toml_edit DocumentMut](https://docs.rs/toml_edit/latest/toml_edit/struct.DocumentMut.html)
- [toml_edit Value::decor_mut](https://docs.rs/toml_edit/latest/toml_edit/enum.Value.html#method.decor_mut)
- [toml_edit Decor](https://docs.rs/toml_edit/latest/toml_edit/struct.Decor.html)

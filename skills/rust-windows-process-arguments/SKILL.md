---
name: rust-windows-process-arguments
description: "Use when a Rust launcher on Windows changes the child argument count, drops an empty value, or misparses quotes and trailing backslashes."
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, windows, argv, command, subprocess, quoting]
---

# Rust Windows Process Arguments

## When to Use

- A native Windows child receives fewer arguments than its Rust launcher intended.
- A path with spaces and a trailing backslash absorbs part of the next argument.
- A launcher needs to preserve empty strings, embedded quotes, or Unicode file names.

## Prerequisites

- Identify the exact executable and how it parses its Windows command line. The fixture runs a native Rust child with `args_os()`.
- Record the intended argument sequence before any quoting or string joining.
- Use a local test executable that compares received arguments directly. Keep production paths and values out of fixture output.

## 1. Inspect the boundary between parent and child

1. Follow values from the caller into `Command::arg`, `Command::args`, or `CommandExt::raw_arg`. Windows supplies a command-line string to the child, which interprets it to produce arguments.
2. Check for quoting already applied upstream. A quoted path in a shell command and an individual path passed through `Command::arg` use different representations.
3. For a standard Windows argument parser, quote and backslash handling depends on the characters immediately before a quote. Adding a quote around each raw value can change a terminating backslash and merge arguments.

## 2. Pass values as arguments

1. Start the actual executable directly. Pass each value once to `arg` or use `args` with the original list. Preserve paths and other OS values as `Path`, `OsStr` or `OsString` through forwarding.
2. Let Rust encode arguments for a native receiver using the standard convention. Use an empty argument value explicitly when the receiving application distinguishes missing and empty.
3. When the target uses its own parsing rules, consult its documentation and test that exact executable separately. Keep the standard native executable path separate from batch files and shell commands.

```rust
let status = std::process::Command::new(tool_path)
    .arg("--output")
    .arg(output_path.as_os_str())
    .arg("--label")
    .arg(label)
    .status()?;
```

## 3. Verify the receiver's argument vector

1. Include a path with spaces and a final backslash, an empty value, Unicode, and a string containing quotes.
2. Spawn a real native child. Compare the argument count, ordering, and values using `args_os()`. A printed command line only shows how the parent represents it.
3. Exercise the actual target's CLI in addition to the echo fixture when it parses options, forwards arguments, or uses a different runtime.

## Example

Run the [native child round-trip fixture](references/trailing-backslash-argv-round-trip.md). It checks the same four values through a manually quoted baseline and Rust's structured argument API.

## Limitations

- The fixture tests a Windows-native Rust executable. Batch files, shells, MSYS argument rewriting, and third-party parsers have separate rules.
- Correct argument delivery does not verify the child's option semantics. Test its intended operation with a harmless fixture if option parsing is relevant.

## Safety and Side Effects

- The example compiles a local executable and runs child modes of that same binary. It passes synthetic strings and opens none of the paths in those strings.
- Resolve the intended executable before starting a process. Avoid recording private paths or sensitive argument values in ordinary diagnostics.

## Related Skills and Documentation

- For shell-level Windows paths and output encoding, see [Windows Shell Reliability](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/windows-shell-reliability/SKILL.md).
- For general Rust development, see [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md).
- See Rust's [Command API](https://doc.rust-lang.org/std/process/struct.Command.html), [Windows argument splitting](https://doc.rust-lang.org/std/process/index.html#windows-argument-splitting), and Microsoft's [C command-line argument rules](https://learn.microsoft.com/en-us/cpp/c-language/parsing-c-command-line-arguments).

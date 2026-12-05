---
name: rust-wasi-preopen-paths
description: "Use when a Rust wasm32-wasip1 command cannot open an existing file because its guest path and host preopened directory map do not agree."
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, webassembly, wasi, preview1, filesystem, nodejs]
---

# Rust WASI Preopen Paths

## When to Use

- A file exists on the Windows host but `std::fs` fails to open it in a Rust WASI command.
- The host launcher passes a native path where the guest expects a path under a configured directory alias.
- A test needs to distinguish an import or startup mismatch from an ordinary guest file-open error.

## Prerequisites

- Record the Rust target and toolchain, host runtime and version, and expected WASI ABI. This workflow covers `wasm32-wasip1` and Node's `node:wasi` Preview 1 implementation.
- Identify the exact file argument in the guest and the absolute local directory that contains the fixture file.
- Use an internally built guest and a fresh directory with synthetic data. Node's WASI module is experimental and is not an isolation boundary for untrusted modules.

## 1. Check the guest format and launcher

1. Compile a Rust command for `wasm32-wasip1` when the host expects the `wasi_snapshot_preview1` import namespace and `_start` command entry point.
2. Inspect `WebAssembly.Module.imports` before treating a startup error as a filesystem problem. Instantiate with `wasi.getImportObject()` and use `wasi.start(instance)` for a command.
3. Keep arguments, environment and preopens explicit. Some launchers default to their own paths or argument list. Create a new WASI instance to test another configuration.

```javascript
const wasi = new WASI({
  version: "preview1",
  args: ["fixture", "/fixtures/input.txt"],
  env: {},
  preopens: { "/fixtures": scratchDirectory },
  returnOnExit: true,
});
```

## 2. Resolve paths in the guest namespace

1. Write the alias and host path as separate values. In the snippet above, `/fixtures` is the guest alias and `scratchDirectory` holds the platform-native absolute path.
2. Pass `/fixtures/input.txt` to the guest. A host path such as `C:\temp\input.txt` is only meaningful on the host side of this mapping.
3. Check the expected file under the real host directory and review the configured alias character for character. Keep the mapped directory limited to the intended inputs.

## 3. Verify the actual guest read

1. Use a small fixture whose contents are independently known. Check that an incorrect alias or missing file yields a deliberate guest error.
2. With the correct alias, assert the guest reads and validates the exact bytes. A successful host-side existence check alone leaves the guest mapping untested.
3. Keep resource mapping, runtime trust, and process isolation as separate decisions. If the shipping runtime differs, repeat the fixture against its documented preopen API and invocation mode.

## Example

Run the [guest path fixture](references/guest-path-and-host-directory.md). It varies the guest alias, tests a missing file and wrong contents, then verifies a read of the expected data.

## Limitations

- The fixture covers a Preview 1 command in Node.js on Windows. Preview 2 components, reactor modules, other hosts, and write access are outside this example.
- Guest error kinds can vary across hosts. The fixture uses explicit exit codes to distinguish file access from wrong contents.

## Safety and Side Effects

- The fixture builds a local Wasm binary and creates a temporary directory with one synthetic input file. The guest only reads that file.
- Keep the preopen limited to fixture data and run a trusted, locally compiled guest. Consult the host's isolation guarantees before accepting untrusted modules.

## Related Skills and Documentation

- For platform-specific Rust targets in Makepad, see [Makepad Platform](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/makepad-platform/SKILL.md).
- For Rust project setup, see [Systems Programming Rust Project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md).
- See the [Rust wasm32-wasip1 target](https://doc.rust-lang.org/rustc/platform-support/wasm32-wasip1.html) and the [Node.js WASI API](https://nodejs.org/docs/latest-v24.x/api/wasi.html).

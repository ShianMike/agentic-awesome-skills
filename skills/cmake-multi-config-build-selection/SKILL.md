---
name: cmake-multi-config-build-selection
description: Fix CMake pipelines that silently build or test the wrong configuration. Verify the selected configuration through the artifact and CTest.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [cmake, ninja, ctest, ci, build]
---

# CMake multi-config build selection

Trace the configuration from the generator to the built artifact, test invocation and install step. A configure cache entry for `CMAKE_BUILD_TYPE=Release` says little about what a multi-config generator actually built.

## When to Use

- A Release job produces Debug behavior, launches the wrong binary, or cannot find its test artifacts.
- A build preset works locally with Ninja but fails with Visual Studio or Ninja Multi-Config.
- A pipeline configures, builds, tests and installs using different configuration selectors.

## Prerequisites

- The generator and build tree in use, along with the configure, build, test and install commands or presets.
- The intended configuration and an observable artifact property that can identify it.
- CMake and CTest 3.24 or later, Ninja and PowerShell 7 for the fixture. It needs no compiler.

## 1. Identify what selects the configuration

1. Check `CMAKE_GENERATOR` in the actual build tree. In CMake code, query the global `GENERATOR_IS_MULTI_CONFIG` property when the distinction matters.
2. For single-config generators, configure with `CMAKE_BUILD_TYPE` and use a separate build tree for each configuration. Inspect the existing cache before reusing a tree.
3. For multi-config generators, check that `CMAKE_CONFIGURATION_TYPES` contains the intended value. Pick the value at build time with `cmake --build <dir> --config <name>`.
4. Inspect project logic that uses `CMAKE_BUILD_TYPE` during configuration. For per-target definitions or options, use configuration expressions such as `$<CONFIG:Release>`.

## 2. Carry the selected value through the pipeline

- Use the same value for `ctest --test-dir <dir> -C <name>` and `cmake --install <dir> --config <name>` when the generator is multi-config.
- Align the `configuration` fields in build and test presets. Keep separate artifact locations or names for concurrent configurations.
- Let CMake resolve test target paths through `add_test(NAME ... COMMAND <target>)` when possible. Review deploy and package steps for hard-coded `Debug` or `Release` paths.

## 3. Verify the built output

- Use an artifact assertion that exposes the configuration, such as a build marker or a test of a configuration-dependent compile definition.
- Reproduce the failing invocation in a fresh build tree. Record the observed artifact and the exact CTest invocation, then repeat with explicit selection.
- Require your intended tests to run. Check test discovery and execution in addition to checking the process exit code.

## Example

[Build and test the same configuration](references/verify-the-built-configuration.md) observes Debug output from a Release-labeled configure invocation, then selects and verifies Release.

## Limitations

- The fixture uses Ninja Multi-Config with `Debug;Release` in that order. Generator defaults and custom configuration names vary.
- The marker fixture does not exercise compiler flags, installation layouts, cross-config targets or packaging. Inspect the actual deployed artifact when those are involved.

## Safety and Side Effects

The example creates a new scratch build tree on every run and invokes local CMake, Ninja and CTest. Use a scratch tree for troubleshooting and verify the destination before installing real artifacts.

## Related Skills and Documentation

- [C++ build tooling](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/cpp-pro/SKILL.md) for generator and build tooling practices.
- [CMake build configurations](https://cmake.org/cmake/help/v3.31/manual/cmake-buildsystem.7.html#build-configurations) for configuration selection.
- [Ninja Multi-Config](https://cmake.org/cmake/help/v3.31/generator/Ninja%20Multi-Config.html) for generator defaults.
- [CTest run tests](https://cmake.org/cmake/help/v3.31/manual/ctest.1.html#run-tests) for `-C` and test selection.

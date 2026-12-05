---
name: cmake-static-package-dependencies
description: Fix CMake installed static-library packages that refer to missing imported dependency targets. Verify find_dependency, relocatable exports, and a real consumer link.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [cmake, c, cpp, packaging, static-library, build-system]
---

# CMake static package dependencies

A static library archive can depend on symbols in another library. The build tree already knows that target, while an installed package has to make its imported targets available to a separate consumer. Inspect the generated package before changing link visibility.

## When to Use

- CMake locates the package config and reports a missing namespaced dependency target during configuration or generation.
- A consumer links in the project's build tree and fails against an installed package.
- A package export works only when the consumer separately calls `find_package()` for an internal dependency.

## Prerequisites

Identify the CMake version, package config and export files, installed library type, and available configurations. Locate the producer's dependency target and its installed namespace. Use a clean consumer project, staging prefix, and build directory.

## 1. Inspect the installed target

- Follow the producer's `target_link_libraries()` and the generated `INTERFACE_LINK_LIBRARIES`. Static archive private dependencies can appear under `$<LINK_ONLY:...>` because consumers still need to resolve their symbols at link time. The link-only expression keeps their compile usage requirements private.
- Check that each referenced namespaced target exists, including after relocation and for each supported configuration. A bare library name or absolute path in the producer's workspace can mask a broken package contract.
- Reproduce the error by building a small program with only the intended `find_package()` call. Disable or control package registry and search-path fallbacks in the test.

## 2. Resolve dependencies in the package config

- Use `CMakeFindDependencyMacro` and `find_dependency()` in the installed package config before including the generated targets that refer to those packages. Preserve the package name, version, and components that the exported target actually requires.
- Keep the producer's link visibility aligned with the dependency's interface. Avoid widening a private link to public just to make the import succeed.
- Use `configure_package_config_file()` and relative install destinations when the package must be relocatable. Let dependency discovery use supported consumer search roots. Restrict lookup to the same prefix only when that layout is part of the package contract.
- Where dependencies differ between static and shared builds, generate the dependency lookup for the export that is actually installed.

## 3. Test the staged consumer

- Configure, build, and install using separate producer and consumer directories. Move the staged prefix and give the consumer only that location. Check the imported artifact paths and link a call that really needs the dependency's symbols.
- Run a small test executable to prove the final link works. Check stale CMake caches and installed config variants before attributing success to the fix.
- Verify platforms, build configurations, package versions, and missing-dependency messages relevant to the project.

## Example

Run the [installed static library fixture](references/link-a-relocated-static-package.md). It reproduces an unresolved private link dependency and verifies a relocated package with an actual consumer build.

## Limitations

- The example has one static dependency and one Windows Release configuration. Shared-library runtime lookup, cross-compilation, dependency version constraints, and multi-configuration package managers need their own checks.
- Finding a config file proves discovery. Building and executing a dependent consumer provides separate link evidence.

## Safety and Side Effects

Use a disposable source and install tree with synthetic dependencies. CMake config and build steps execute project code. Inspect unfamiliar package configs before running them, and choose a scratch prefix so installation does not change machine package directories.

## Related Skills and Documentation

- [CMake package import and export guide](https://cmake.org/cmake/help/v3.31/guide/importing-exporting/index.html)
- [CMakeFindDependencyMacro](https://cmake.org/cmake/help/v3.31/module/CMakeFindDependencyMacro.html)
- [CMake `LINK_ONLY`](https://cmake.org/cmake/help/v3.31/manual/cmake-generator-expressions.7.html#genex:LINK_ONLY)
- [C++ Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/cpp-pro/SKILL.md)

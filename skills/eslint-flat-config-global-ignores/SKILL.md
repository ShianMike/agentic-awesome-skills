---
name: eslint-flat-config-global-ignores
description: Fix ESLint flat configs that still lint generated paths. Choose global or config-specific ignores and verify which files and rules run.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [eslint, javascript, flat-config, linting, ci]
---

# ESLint flat config global ignores

Use a global ignore for a path the entire lint run should skip. An ignore inside a configuration object with rules can exclude a path from that object while other matching rules still run on it.

## When to Use

- Generated files are linted even though they match an `ignores` pattern.
- Moving settings during a flat config migration changed the files visited by the common lint command.
- A project needs to exclude output folders while preserving lint rules for handwritten sources.

## Prerequisites

- The project's installed ESLint version and actual lint command, including its working directory and any explicit config path.
- One generated path to exclude and one representative source path that must still be linted.
- Node.js 24 and ESLint 10 for the fixture. Use the project's pinned versions when applying the workflow.

## 1. Identify where the unwanted rule comes from

1. Reproduce the lint run on a narrow set of paths. Record which file paths and rule IDs appear in the JSON formatter output.
2. Inspect the actual flat configuration array and determine which objects apply to the generated file.
3. Check whether the relevant ignore lives in an object that also sets `files`, `rules` or another per-file property. Other matching objects may still lint that file.

## 2. Apply the exclusion at the intended scope

- Use `globalIgnores([...])` from `eslint/config` for a path that should be excluded from the whole run. Keep an ignore-only object for an older flat config version that supports that form.
- Keep per-object ignores when only a rule group should skip certain files. Test the remaining rules for the excluded paths.
- Match the intended directory depth and evaluate relative patterns using the location ESLint documents for the actual command. Check recursive patterns and any exceptions together.
- Verify that config overrides and lint command flags still respect the intended exclusions in local runs and CI.

## 3. Check selection and retained coverage

- Run directory discovery and assert that the generated file is absent from the lint results.
- Introduce a deliberate violation in a synthetic source file and confirm that the intended rule still reports it.
- If CI passes individual filenames directly, test its explicit-path behavior as a separate case.

## Example

[Compare scoped and global lint ignores](references/verify-generated-file-exclusion.md) shows a generated file skipping one rules object while another still reports a violation. It verifies that a global ignore excludes the generated file and preserves the source rule.

## Limitations

- The fixture uses the flat config Node API, built-in rules and a single root directory pattern. Real monorepo lookup, plugins, legacy configurations and explicit-file warnings require their own checks.
- Prefer reviewing the full list of intentionally excluded paths before adding broad patterns.

## Safety and Side Effects

The example writes two synthetic JavaScript files to a fresh scratch tree. Changing lint configuration can affect CI coverage. Check the existing source set before committing an exclusion.

## Related Skills and Documentation

- [TypeScript expert](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/typescript-expert/SKILL.md) for JavaScript and TypeScript project tooling diagnostics.
- [ESLint flat configuration](https://eslint.org/docs/latest/use/configure/configuration-files#globally-ignore-files-with-ignores) for configuration object scope.
- [ESLint ignore files](https://eslint.org/docs/latest/use/configure/ignore) for global patterns, directory traversal and explicit-file handling.

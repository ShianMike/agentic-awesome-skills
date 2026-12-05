---
name: stryker-mutant-test-selection
description: Turn a surviving StrykerJS mutant into a focused JavaScript regression test. Verify the exact mutation and keep equivalent or untested cases visible.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [javascript, nodejs, stryker, mutation-testing, test-quality]
---

# StrykerJS tests for surviving mutants

A survivor identifies a substituted behavior the selected suite allowed. Use the actual replacement and the public contract to decide whether a meaningful input can distinguish the mutant from the original.

## When to Use

- Stryker reports a surviving mutation around a threshold, fallback, or branch with existing tests.
- The regular suite passes and a reviewer needs evidence that the tests catch a specified behavior change.
- A mutation report changed after test selection, runner configuration, or a dependency upgrade.

## Prerequisites

Identify the Stryker core and runner versions, test command, target source, and report containing the mutant. Run the unmodified suite first. Review global setup, imports, and environment because the runner executes application tests repeatedly.

## 1. Identify the changed behavior

- Read the original code at the reported location and the exact replacement in the report. Match by source region and mutation contents when rerunning, because report-local IDs can change.
- Check the meaning of the reported status in the configured runner. The command runner uses exit codes and cannot report per-test coverage. Treat timeouts and runner errors separately from a test demonstrating the wrong behavior.
- Derive a distinguishing input from the contract. For an inclusive threshold changed to exclusive, choose the exact threshold and assert the public result. If supported inputs cannot distinguish the behavior, record the reason before considering an equivalent-mutant exception.

## 2. Add a focused assertion and reconcile the report

- Keep the usual nearby cases and add the smallest boundary assertion that distinguishes the mutant. Run the normal suite on the original implementation to establish the test is valid.
- Run Stryker again with the same mutation scope, runner, and report settings. Check the named mutant changed from `Survived` to `Killed` and that the test outcome explains the change.
- Review any remaining survivors or unavailable cases individually. Keep test isolation and regular suite failures visible when interpreting a score.

## 3. Report the evidence

- Record the source expression, replacement, distinguishing input, baseline and new status, and the exact test command.
- Explicitly scope the claim to the target and runner. A higher mutation score does not establish correctness for other inputs or code paths.

## Example

Run [kill the inclusive-boundary mutant](references/kill-a-threshold-mutant.md). Tests for points below and above a threshold leave the exclusive replacement alive. A test at the threshold kills that exact mutant.

## Limitations

- The fixture uses StrykerJS 10.1.1 with the command runner and Node's test runner. It does not test incremental caches, framework-specific runners, timeout classification, or equivalent mutants.
- Mutant survival alone is inconclusive when the test set or runtime environment changed. Compare consistent runs.

## Safety and Side Effects

Run mutation tests on a short isolated module and synthetic inputs. The example installs a pinned package in a scratch directory and uses only the local JSON reporter. Reports can contain source text and stay in the project's authorized storage.

## Related Skills and Documentation

- [StrykerJS configuration](https://stryker-mutator.io/docs/stryker-js/configuration/)
- [StrykerJS reports](https://stryker-mutator.io/docs/stryker-js/configuration/#jsonreporter-object)
- [Node.js test runner](https://nodejs.org/download/release/v24.12.0/docs/api/test.html)
- [Property-based Testing](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/property-based-testing/SKILL.md)

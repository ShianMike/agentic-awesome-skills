---
name: rust-tracing-layer-filters
description: Scope Rust tracing-subscriber filters to individual output layers and verify event routing when a global threshold silences another sink.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-02"
tags: [rust, tracing, observability, logging, testing]
---

# Rust tracing layer filters

## When to Use

- A Rust service sends diagnostics to multiple `tracing-subscriber` layers with different event policies.
- Raising the console threshold also removes events from a file, test collector, or telemetry layer.
- Moving a filter to one sink requires verification of events that each sink should receive and drop.

## Prerequisites

- Locate the subscriber assembly and identify which layers each policy governs.
- Check the project's `tracing-subscriber` version and feature flags. The example uses `Registry` and per-layer filtering with version 0.3.23.
- Identify a local test entry point that can install a scoped subscriber and emit representative events.

## Workflow

1. **Describe the routing policy.** Record the expected levels or targets for each sink, including boundaries. For example, the console receives `WARN` and `ERROR`, while the archive retains `DEBUG` through `ERROR`.
2. **Find global thresholds.** Read the whole subscriber assembly. An independently attached `LevelFilter` or a layer that vetoes metadata in `Layer::enabled` can disable an event for the entire subscriber. Preserve any global policy that is intended to apply to every sink.
3. **Scope sink-specific filters.** Apply `with_filter` to the layer that owns each rule before adding it to the registry. Use a per-layer `LevelFilter` for a level threshold. If routing depends on targets or span context, check the appropriate filter API and test those criteria directly.
4. **Assert delivery at each sink.** Use one scoped subscriber per case, emit from the same callsites, and record delivery independently. Cover a level that only the permissive sink accepts, one both sinks accept, and one both drop. Add target and span cases when the routing policy uses them.
5. **Validate with the application's effective configuration.** Check its feature flags and filter sources, then run its relevant tests and inspect the expected output from a representative command. Report the observed routing and any unverified sinks.

## Example

The [routing fixture](references/verify-layer-routing.md) reproduces a global `WARN` threshold suppressing archive diagnostics. It then verifies that a console `WARN` layer and an archive `DEBUG` layer receive their expected events under the same callsites.

## Limitations

- Callsite filters and compile-time maximum levels may prevent an event from reaching the registry. A per-layer filter only acts on events available to the subscriber.
- A test that captures callbacks verifies delivery to that layer. Buffering, output formatting, and export behavior require checks against those sinks.
- The fixture exercises event-level thresholds. Filters that use span context or field values require cases for those inputs.

## Safety and Side Effects

- Review destination access, event contents, retention, and expected volume before increasing verbosity in a deployed application.
- Use synthetic values in diagnostic fixtures and keep existing redaction policies in effect.
- Use a scoped subscriber for the example so the process-wide default remains available to the application or test runner.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md) for general Rust development.
- [Distributed Tracing](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/distributed-tracing/SKILL.md) for trace propagation across service boundaries.
- [Filtering with layers](https://docs.rs/tracing-subscriber/0.3.23/tracing_subscriber/layer/#filtering-with-layers) and [per-layer filtering](https://docs.rs/tracing-subscriber/0.3.23/tracing_subscriber/layer/#per-layer-filtering) in the official subscriber documentation.

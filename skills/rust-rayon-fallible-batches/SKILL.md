---
name: rust-rayon-fallible-batches
description: Keep Rust Rayon batches from partially publishing on error. Use for par_iter, try_for_each, and fallible imports that need stable row diagnostics and an explicit commit boundary.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, rayon, concurrency, data-import]
---

# Rust Rayon Fallible Batches

## When to Use

- A Rayon worker can reject input after another worker has written output.
- A batch returns an error but leaves published rows, files, or events behind.
- An import must report the earliest bad input row consistently across worker counts.

## Prerequisites

- Access to the batch entry point, the Rayon iterator, and the function that publishes results.
- Rust and Cargo, with the repository's resolved Rayon version.
- A small batch with valid and invalid records, plus a disposable sink for testing.

## 1. Trace work and publication

- Find writes inside `try_for_each`, `try_for_each_with`, and any helpers called by parallel iterators.
- Identify changes a caller can observe after failure, including database writes, appended files, sent messages, and mutated shared state.
- Compare the actual sink with the promised behavior. Per-record changes may be intentional for a resumable import. A whole-batch guarantee needs a separate publication boundary.
- Rayon attempts to stop work after an error. Workers can already have changed the sink by then, and the returned error can vary when several inputs fail.

## 2. Prepare candidate values in parallel

- Attach a source row number or stable record ID before applying parallel filters or transforms. Carry that identifier in errors.
- Make worker closures return `Result<Prepared, RowError>`. Keep their output private until preparation succeeds for the whole batch.
- For indexed input such as a slice, collect `Vec<Result<Prepared, RowError>>` in input order. Then collect those results sequentially to return the first bad input row. Every input is prepared in this variant.
- When any error is sufficient, use a parallel `collect::<Result<Vec<_>, _>>()` to discard prepared successes on failure. Use explicit positions and check ordering before consuming output if sequence matters.
- Keep staging bounded. If inputs exceed the memory budget, consider private temporary artifacts or transaction-backed staging and preserve the caller's visibility guarantees.

## 3. Publish only after successful preparation

- On a preparation error, return the row diagnostic and preserve the previously visible state.
- After success, publish through the destination's normal commit operation. Reuse a database transaction or an atomic publication operation when the sink supports one.
- Test commit failures and concurrent readers separately. A sequence of individually successful writes can still leave partial output if a later write fails.
- Verify wrong inputs leave the old state intact and valid inputs publish every expected result. Test multiple invalid rows if error order is part of the contract.

## Example

Follow [Prepare in parallel, then publish](references/prepare-before-publish.md). It demonstrates a partially changed sink on error and verifies that staging preserves the original records and the input order.

## Limitations

- Deterministic error selection for an indexed input buffers every result and trades early cancellation for a stable diagnostic.
- A single Rust vector in the fixture has one owner during publication. External persistence, cancellation, and multi-reader visibility require separate verification.
- Preparation uses CPU-bound work. Profile the real workload before selecting a pool size.

## Safety and Side Effects

- Run the example in a scratch Cargo project. It writes build artifacts locally and uses an in-memory sink.
- Use the destination's existing transaction and retry behavior. Validate it with a disposable destination before changing a real importer.

## Related Skills and Documentation

- [General Rust coding guidelines](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/super-code/rust/SKILL.md)
- [SQLx SQLite transactions](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/sqlx-sqlite-transactions/SKILL.md) for committing batches to SQLite.
- [Rayon ParallelIterator::try_for_each](https://docs.rs/rayon/1.12.0/rayon/iter/trait.ParallelIterator.html#method.try_for_each)
- [Rayon IndexedParallelIterator](https://docs.rs/rayon/1.12.0/rayon/iter/trait.IndexedParallelIterator.html)
- [Rayon FromParallelIterator](https://docs.rs/rayon/1.12.0/rayon/iter/trait.FromParallelIterator.html) for parallel collection of `Result`.

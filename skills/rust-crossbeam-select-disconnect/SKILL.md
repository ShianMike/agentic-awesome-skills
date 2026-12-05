---
name: rust-crossbeam-select-disconnect
description: Fix Rust Crossbeam select loops that keep waking on a disconnected receiver. Drain buffered work, retire closed branches, and verify the remaining channels make progress.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, crossbeam, concurrency, channels, shutdown]
---

# Rust Crossbeam Select Disconnect

## When to Use

- A `crossbeam_channel` worker spins after the last sender is dropped.
- A `select_biased!` branch keeps returning a receive error and prevents another ready receiver from being serviced.
- One input channel can close while a multiplexed loop still has work on other channels.

## Prerequisites

- The select loop and ownership of all sender and receiver clones.
- The intended shutdown contract, including what to drain and when the loop should return.
- A locally reproducible case with a queued message on a second channel.

## 1. Trace readiness and channel ownership

- Find the `Err(RecvError)` branches and check what happens on the next loop iteration. A disconnected receive is immediately ready once its buffer is empty.
- Check sender lifetimes, including clones held by supervisors or callbacks. A live sender can keep a receiver open.
- Confirm whether buffered work must be drained after sender disconnect. A receiver can still deliver queued messages until it reports its terminal receive error.
- Check selection policy. `select_biased!` chooses the first ready operation. Unbiased `select!` also treats a disconnected operation as ready.

## 2. Retire the branch at its terminal receive

- If closure ends all work, exit the select loop after fulfilling the shutdown contract.
- If other channels must stay active, handle the closed branch once and exclude it from later selection.
- For a fixed set of macro branches, replace the closed receiver with `crossbeam_channel::never()` of the same type. Keep a count or explicit state for the active inputs.
- For dynamic selection, complete the selected operation and remove its registration with `Select::remove`. Keep the associated state consistent with the remaining registrations.
- Stop or await a separate shutdown signal once the last input closes. A selection containing only `never()` receivers has no ready input.

## 3. Prove that available work continues

- Queue known values before dropping the senders. Assert pending values are received before closure is handled.
- Make the closed branch higher priority in a small biased fixture so repeated closure is reproducible without sleeps.
- Assert remaining input is consumed and each closure transition occurs once. Check a case with all inputs closed and empty.
- Repeat the scenario through the real worker entry point if it owns cancellation, reconnection, or thread shutdown.

## Example

Run [Retire closed select branches](references/retire-closed-branches.md). A closed jobs receiver wins twice while control input is ready. After retiring it, the worker consumes the control message and exits after both closures.

## Limitations

- The deterministic fixture enqueues messages before entering the loop. Thread scheduling, reconnections, and sustained-load fairness need separate validation.
- Retiring a disconnected branch addresses terminal readiness. A live, consistently ready high-priority branch can still delay lower-priority work.

## Safety and Side Effects

- Run the fixture in a scratch Cargo project. It creates local build artifacts and uses in-memory channels.
- Changes to closure behavior can affect delivery of queued work. Verify the existing shutdown and retry contract with disposable inputs before changing a worker.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Robius Matrix integration](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/robius-matrix-integration/SKILL.md) uses Crossbeam senders for desktop updates.
- [Crossbeam channel disconnection](https://docs.rs/crossbeam-channel/0.5.17/crossbeam_channel/#disconnection)
- [Crossbeam select_biased](https://docs.rs/crossbeam-channel/0.5.17/crossbeam_channel/macro.select_biased.html)
- [Crossbeam never receiver](https://docs.rs/crossbeam-channel/0.5.17/crossbeam_channel/fn.never.html)
- [Crossbeam dynamic Select](https://docs.rs/crossbeam-channel/0.5.17/crossbeam_channel/struct.Select.html)

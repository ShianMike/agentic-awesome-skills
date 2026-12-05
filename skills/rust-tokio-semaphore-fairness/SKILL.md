---
name: rust-tokio-semaphore-fairness
description: Diagnose head-of-line blocking in Tokio Semaphore when acquire_many queues ahead of a small request. Verify class reservations and the total limit.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-02"
tags: [rust, tokio, semaphore, concurrency, testing]
---

# Rust Tokio semaphore fairness

## When to Use

- A Tokio task requesting one permit waits behind an earlier task requesting several permits.
- Metrics show spare capacity before a bulk request, yet a later smaller request stalls.
- An application needs an explicit capacity reservation for request classes with different sizes.

## Prerequisites

- Identify the shared resource, its total permit budget, and every acquisition site.
- Record which operations request multiple permits and when active work releases them.
- Confirm whether callers require one fair queue or separate capacity reservations.

## Workflow

1. **Reproduce the request order.** Hold enough permits that one remains, then poll a request that needs two permits. Poll a later single-permit request and verify that it also waits. A Tokio semaphore services requests in order, and a request at the head can reserve permits while waiting for the rest.
2. **Check the release path.** Release the active work and verify both queued requests complete. Distinguish normal queueing from a permit held past its intended lifetime or a request larger than the pool can satisfy.
3. **Choose a policy that meets the resource contract.** Keep a shared queue when fairness across classes is expected. If the application needs reserved capacity, assign separate semaphores whose limits sum to the intended total. Ensure each class can obtain the maximum request it is allowed to make.
4. **Verify the intended admission behavior.** Test a bulk waiter and a small request under the same occupancy and total capacity. Confirm which requests can proceed and that capacity is restored when their guards drop.
5. **Check real contention and shutdown.** Test the application's actual permit lifetime, cancellation, and closed-pool behavior. If allocations can change dynamically, verify the total resource limit across that change.

## Example

Run [Verify shared and reserved permits](references/verify-shared-and-reserved-permits.md). The fixture shows a single request waiting behind a bulk request and then verifies the behavior after reserving one of three permits for small requests.

## Limitations

- The fixture directly polls the requested order on a current-thread runtime. Production latency and fairness across sources require additional tests.
- Separate pools reserve capacity per class. An idle reservation may leave capacity unused by other classes.
- The example uses one resource and fixed limits. Operations that need several independent limits require an acquisition policy and tests for it.

## Safety and Side Effects

- Run the example in a scratch Cargo project. It uses local memory and writes build artifacts.
- Keep the total permit limit tied to the real resource budget when changing admission policy.
- Review every acquisition and error path to ensure permits are held for the complete operation and released when it ends.

## Related Skills and Documentation

- [Rust async patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-async-patterns/SKILL.md)
- [Tokio cancellation-safe I/O](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-tokio-cancellation-safe-io/SKILL.md)
- [Tokio Semaphore fairness](https://docs.rs/tokio/latest/tokio/sync/struct.Semaphore.html)
- [Tokio Semaphore::acquire_many](https://docs.rs/tokio/latest/tokio/sync/struct.Semaphore.html#method.acquire_many)

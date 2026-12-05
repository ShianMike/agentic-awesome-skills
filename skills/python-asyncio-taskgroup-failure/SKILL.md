---
name: python-asyncio-taskgroup-failure
description: Stop sibling asyncio work when one dependent operation fails. Compare gather and TaskGroup, and verify cancellation and cleanup before the caller returns.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [python, asyncio, taskgroup, cancellation, structured-concurrency]
---

# Python asyncio task-group failure handling

Default `asyncio.gather()` can raise the first child error while sibling tasks are still running. When the tasks share the fate of one request or operation, use a boundary that owns cancellation and waits for cleanup before the caller proceeds.

## When to Use

- A sibling operation writes or emits a completion after the caller reports the batch failed.
- An asyncio operation closes a resource while a child still references it.
- A `gather()` call is being migrated to `TaskGroup` and the caller must handle grouped failures.

## Prerequisites

Record the Python version and identify the task owner, awaited tasks, shared resources, and expected error policy. `asyncio.TaskGroup` requires Python 3.11 or later. Trace tasks created in child functions too, because a detached task has a different owner.

## 1. Define which tasks share a lifetime

- Decide whether one child failure invalidates the operation or each result remains useful. Check whether failures currently propagate immediately, are returned as values, or are caught within a child.
- For fail-fast work, use `async with asyncio.TaskGroup()` and create the dependent tasks through that group. Treat exit from the context as the point at which its tasks have finished. Read successful results after the group exits.
- For independent outcomes, choose an explicit policy for collecting and handling every result. A caller may need to finish all work even if one task fails.

## 2. Keep cancellation and cleanup observable

- Keep owned resources open until their tasks have finished. Put cleanup in `finally` or an async context manager, and propagate `CancelledError` after cleanup when you catch it explicitly.
- Handle the relevant `ExceptionGroup` members with `except*` or an appropriate boundary. Keep unexpected errors visible. Test any special behavior for timeouts or parent cancellation on the supported Python releases.
- Cancellation is cooperative. Give blocked calls and cleanup a suitable deadline. Effects that completed earlier need their own transaction, idempotency, or recovery policy.

## 3. Test the failure boundary

- Use synchronization primitives to ensure a sibling is running before forcing the other child to fail. Assert task completion and cleanup before the expected exception reaches dependent code.
- Verify that a sibling cannot publish a late result after the failed group returns. Test successful operation, cancellation of the parent, and failure during cleanup where those paths matter.
- Report the original exception shape, whether the sibling was pending when the caller handled it, and the corrected ordering.

## Example

Run the [dependent tasks fixture](references/wait-for-sibling-cleanup.md) to see a pending sibling resume after a `gather()` error and verify a `TaskGroup` cancels it and waits for cleanup.

## Limitations

- This fixture uses asyncio events and pure in-memory markers. Native operations, other async backends, real retries, transactions, and process pools need separate checks.
- Tasks created outside the group retain their own lifetime. Verify ownership wherever the application starts background work.

## Safety and Side Effects

Inject test failures against synthetic inputs. The example releases and awaits its own baseline task so it cannot survive the fixture. Validate recovery separately before applying cancellation to an external write.

## Related Skills and Documentation

- [Python asyncio task groups](https://docs.python.org/3.14/library/asyncio-task.html#task-groups)
- [Python asyncio gather](https://docs.python.org/3.14/library/asyncio-task.html#asyncio.gather)
- [Python Patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/python-patterns/SKILL.md)

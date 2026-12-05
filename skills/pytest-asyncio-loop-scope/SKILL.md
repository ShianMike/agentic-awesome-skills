---
name: pytest-asyncio-loop-scope
description: Diagnose pytest-asyncio fixtures that outlive or disagree with the test event loop. Align fixture caching, loop ownership, and teardown for async resources.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [python, pytest, pytest-asyncio, fixtures, asyncio, testing]
---

# pytest-asyncio event loop scope

An async fixture has a caching scope and an event loop scope. A test can reuse the fixture object while running in a different event loop. Diagnose the resource's loop ownership before changing fixture lifetimes.

## When to Use

- A test fails with a pending `Future` bound to a different loop or a resource that tries to use a closed loop.
- A fixture appears to work for one test and breaks after it is shared across tests.
- A pytest-asyncio version or configuration migration changes how async fixtures are collected or scheduled.

## Prerequisites

Read the installed pytest and pytest-asyncio versions, fixture decorators, test markers, and effective pytest configuration. Confirm the resource actually binds to an event loop. Use a pending operation in the regression test so an already-resolved future cannot hide the mismatch.

## 1. Identify the running loops

- Check plugin mode and whether the async fixture uses `pytest_asyncio.fixture` and the test has an `asyncio` mark. In strict mode be explicit about both.
- Record the fixture caching scope, the fixture's `loop_scope`, and the test's `loop_scope` separately. Check `asyncio_default_fixture_loop_scope` and `asyncio_default_test_loop_scope` when these are implicit. Defaults can change with version.
- Compare `asyncio.get_running_loop()` at construction, the first real operation, and teardown. Some resources bind on first use, so a successful constructor alone does not settle ownership.

## 2. Align lifetimes with the smallest shared scope

- Use a function-scoped fixture and function-scoped tests when the resource can be recreated and each test should get isolated state.
- When reuse is needed, give the loop-bound fixture and its consumers a matching explicit loop scope, such as `module`. The fixture loop scope must be at least as broad as its caching scope. Use the same collector consistently for tests sharing a resource.
- Keep the teardown in the fixture's ownership boundary and stop pending work before closing the loop. Close the client or session through its async protocol. Apply broad pytest configuration changes only when the affected suites require them.

## 3. Verify reuse and isolation

- Reproduce the wrong-loop behavior using at least one pending operation. Run a single test and the whole affected module with the corrected scopes.
- Check that the shared resource actually gets reused, gives separate results for separate requests, and cleans up on its owning loop.
- Run adjacent modules to detect state leakage when widening a scope. If the fixture still fails, check application code that starts its own loops or tasks outside pytest's lifecycle.

## Example

Use [a pending future across two test scopes](references/exercise-the-fixture-on-its-own-loop.md) to reproduce the loop mismatch and verify a module-scoped repair.

## Limitations

- The fixture uses CPython asyncio and pytest-asyncio. Trio, AnyIO backends, application servers, and customized loop factories have their own ownership rules.
- The fixture checks one module and a synthetic resource. Use integration tests for actual clients, parallel workers, and asynchronous cancellation.

## Safety and Side Effects

Review project `conftest.py` and plugin startup before invoking tests. Collection runs code. Use a scratch test root and synthetic fixtures first. The example sends no network requests and writes only test reports and ordinary cache files in the scratch directory.

## Related Skills and Documentation

- [pytest-asyncio concepts](https://pytest-asyncio.readthedocs.io/en/stable/concepts.html)
- [Async fixture decorators and loop scope](https://pytest-asyncio.readthedocs.io/en/stable/reference/decorators/index.html)
- [pytest-asyncio configuration](https://pytest-asyncio.readthedocs.io/en/stable/reference/configuration.html)
- [pytest Skill](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/pytest-skill/SKILL.md)

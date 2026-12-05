---
name: node-asynclocalstorage-event-boundaries
description: Diagnose Node.js AsyncLocalStorage context leaking into sibling event handlers. Scope request context to its callback and verify asynchronous propagation and restoration.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [nodejs, async-context, async-hooks, events, observability]
---

# Node.js AsyncLocalStorage event boundaries

`AsyncLocalStorage.enterWith()` affects the rest of the current synchronous execution. `EventEmitter.emit()` calls listeners synchronously, so a request listener using `enterWith()` can leave later listeners in its context. Work scheduled by those listeners may inherit it too.

## When to Use

- Audit events or logs acquire a request ID from an unrelated event handler.
- A listener registered before a request still inherits that request's store when another listener changes it.
- A callback boundary loses context or leaves the outer caller using the wrong store.

## Prerequisites

Identify the Node.js version, the owning `AsyncLocalStorage` instance, and the callbacks before and after each emission. Log synthetic context IDs around the dispatch point. Find the code that creates asynchronous work and the point at which a callback obtains its store.

## 1. Find the context owner

- Compare `getStore()` before emission, in each synchronous listener, within async work initiated in the listener, and after emission. An event listener normally uses the context in which it is called.
- Check for `enterWith()` on shared synchronous call paths. Identify which work should inherit the request and which observers should inherit the caller's outer context.
- Treat a shared store object as shared mutable data. Cross-request context isolation also requires a separate store value for each request or values that are intentionally immutable.

## 2. Apply a bounded context

- Use `storage.run(store, callback)` around the work that owns the new context. Create or schedule the descendant work within the callback. Inspect error paths and return ownership when the callback unwinds.
- Where a deferred callback should use the context present at registration, use `AsyncLocalStorage.bind()` or `snapshot()` where supported and capture in the intended scope. Keep the wrapped function reference if listener removal depends on identity.
- Use `AsyncResource` when bridging a callback API that does not propagate context correctly. Verify the specific boundary before adding wrappers to unrelated listeners.

## 3. Verify observers and descendants

- Assert a synthetic request ID in the synchronous handler and its queued work. Assert the caller's original context in sibling listeners, their async work, and subsequent dispatches.
- Include a nested outer store alongside the case where there is no store. Check interleaving and errors when the real service can overlap requests.
- Keep request identity and authorization checks explicit. Context propagation alone does not establish identity or enforce access control.

## Example

[Keep the sibling listener in the outer context](references/restore-the-emitter-context.md) runs two event emissions and verifies the trace before and after the context change.

## Limitations

- The fixture uses Node.js built-ins, two listeners, and microtasks. Native add-ons, worker threads, thenables, tracing integrations, and third-party emitters require their own checks.
- Results apply to the chosen context entry and callback boundaries. Other work created within a scope may intentionally inherit it.

## Safety and Side Effects

Use synthetic IDs in traces. Keep secrets and request payloads out of logs and out of long-lived stores. The example uses in-memory events and does not open network connections.

## Related Skills and Documentation

- [Node.js asynchronous context tracking](https://nodejs.org/download/release/v24.12.0/docs/api/async_context.html)
- [Node.js synchronous event listeners](https://nodejs.org/download/release/v24.12.0/docs/api/events.html#asynchronous-vs-synchronous)
- [Node.js Backend Patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/nodejs-backend-patterns/SKILL.md)

# Restore the emitter's context after a request listener

Save as `verify-context.mjs` in a scratch directory. A shared emitter runs a request listener and a sibling observer. The observer inherits the caller's context. Each schedules a microtask so the test covers context propagation as well as synchronous restoration.

```javascript
import assert from "node:assert/strict";
import { AsyncLocalStorage } from "node:async_hooks";
import { EventEmitter } from "node:events";

const storage = new AsyncLocalStorage();
const emitter = new EventEmitter();
const broken = process.argv.includes("--enter-with");
const events = [];

function observe(phase, event) {
  events.push([event, phase, storage.getStore() ?? null]);
}

emitter.on("message", (id) => {
  const handle = () => {
    observe("handler", id);
    queueMicrotask(() => observe("handler-task", id));
  };

  if (broken) {
    storage.enterWith(id);
    handle();
  } else {
    storage.run(id, handle);
  }
});

emitter.on("message", (id) => {
  observe("observer", id);
  queueMicrotask(() => observe("observer-task", id));
});

function dispatch(id) {
  emitter.emit("message", id);
  observe("after-emit", id);
}

storage.run("outer", () => dispatch("first"));
dispatch("second");
await new Promise((resolve) => setImmediate(resolve));

console.log(JSON.stringify(events));
assert.deepEqual(events, [
  ["first", "handler", "first"],
  ["first", "observer", "outer"],
  ["first", "after-emit", "outer"],
  ["second", "handler", "second"],
  ["second", "observer", null],
  ["second", "after-emit", null],
  ["first", "handler-task", "first"],
  ["first", "observer-task", "outer"],
  ["second", "handler-task", "second"],
  ["second", "observer-task", null],
]);
```

```text
node verify-context.mjs --enter-with
node verify-context.mjs
```

The first run fails the trace assertion after the observer, outer caller, and observer microtask acquire the request's store. The second run keeps context for request-owned work. The first observer sees `outer` and the second observer sees no store. Both outer callers retain their own context after the emission.

# Verify the listener registration boundary

A local producer announces startup and a snapshot in the same `process.nextTick()` callback. The harness records whether each event had a listener at the time of emission. The serial baseline and cancellation case abort on the following turn. Success and producer failure are checked without aborting, so cancellation cannot mask a listener leak.

Save the JavaScript block as `verify-event-waits.mjs`. Run the four modes from a scratch directory with Node.js 24. They use only built-in modules.

```text
node verify-event-waits.mjs serial
node verify-event-waits.mjs registered
node verify-event-waits.mjs source-error
node verify-event-waits.mjs cancel
```

```javascript
import assert from 'node:assert/strict';
import { EventEmitter, getEventListeners, once } from 'node:events';
import process from 'node:process';

const mode = process.argv[2];
if (!['serial', 'registered', 'source-error', 'cancel'].includes(mode)) {
  throw new Error('Choose serial, registered, source-error, or cancel');
}

async function receive(emitter, options, payloads) {
  const started = once(emitter, 'started', options);
  if (mode === 'serial') {
    payloads.push(await started);
    payloads.push(await once(emitter, 'snapshot', options));
    return;
  }
  const snapshot = once(emitter, 'snapshot', options);
  payloads.push(...await Promise.all([started, snapshot]));
}

const emitter = new EventEmitter();
const controller = new AbortController();
const { signal } = controller;
const payloads = [];
const delivery = [];
const receiver = receive(emitter, { signal }, payloads).then(
  () => null,
  error => error.code,
);

await new Promise(resolve => {
  process.nextTick(() => {
    if (mode === 'source-error') {
      const failure = Object.assign(new Error('synthetic source failure'), { code: 'E_FIXTURE' });
      delivery.push(['error', emitter.emit('error', failure)]);
    } else if (mode !== 'cancel') {
      delivery.push(['started', emitter.emit('started', 'weather-briefing')]);
      delivery.push(['snapshot', emitter.emit('snapshot', 2, 'ok')]);
    }
    if (mode === 'serial' || mode === 'cancel') {
      setImmediate(() => {
        controller.abort();
        resolve();
      });
    } else {
      resolve();
    }
  });
});

const failure = await receiver;
assert.equal(signal.aborted, mode === 'serial' || mode === 'cancel');
const remaining = [
  emitter.listenerCount('started'),
  emitter.listenerCount('snapshot'),
  emitter.listenerCount('error'),
  getEventListeners(signal, 'abort').length,
];
console.log(JSON.stringify({ node: process.version, mode, delivery, payloads, failure, remaining }));
assert.deepEqual(remaining, [0, 0, 0, 0]);

switch (mode) {
  case 'serial':
    assert.deepEqual(delivery, [['started', true], ['snapshot', false]]);
    assert.deepEqual(payloads, [['weather-briefing']]);
    assert.equal(failure, 'ABORT_ERR');
    process.exitCode = 1;
    break;
  case 'registered':
    assert.deepEqual(delivery, [['started', true], ['snapshot', true]]);
    assert.deepEqual(payloads, [['weather-briefing'], [2, 'ok']]);
    assert.equal(failure, null);
    break;
  case 'source-error':
    assert.deepEqual(delivery, [['error', true]]);
    assert.deepEqual(payloads, []);
    assert.equal(failure, 'E_FIXTURE');
    break;
  case 'cancel':
    assert.deepEqual(delivery, []);
    assert.deepEqual(payloads, []);
    assert.equal(failure, 'ABORT_ERR');
    break;
}
```

The serial mode exits 1 after confirming the first payload, no listener for the second emission, and an aborted pending wait. The preregistered mode exits 0 with both payloads. The error and cancel modes exit 0 after verifying their respective failure signals. Every mode checks that it leaves no event or abort listeners.

The `setImmediate()` cancellation is a deterministic test boundary. A real caller must choose a cancellation point based on its operation and caller contract.

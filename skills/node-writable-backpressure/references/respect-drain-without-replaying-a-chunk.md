# Respect drain without replaying a chunk

Save as `verify-writable.mjs` and run with Node.js 24. Each write delivers one byte on a later event-loop turn. The fixture checks the peak queue before native writes complete and the final bytes after the sink finishes.

```javascript
import assert from "node:assert/strict";
import { once } from "node:events";
import { Writable } from "node:stream";
import { finished } from "node:stream/promises";

const expected = Array.from({ length: 12 }, (_, index) => index + 1);
const received = [];
const bypass = process.argv.includes("--keep-writing");
const highWaterMark = 3;
const sink = new Writable({
  highWaterMark,
  write(chunk, _encoding, done) {
    setImmediate(() => {
      received.push(...chunk);
      done();
    });
  },
});

let peakQueuedBytes = 0;
let drainWaits = 0;
try {
  for (const value of expected) {
    const ready = sink.write(Buffer.of(value));
    peakQueuedBytes = Math.max(peakQueuedBytes, sink.writableLength);
    if (!ready && !bypass) {
      await once(sink, "drain", { signal: AbortSignal.timeout(5_000) });
      drainWaits += 1;
    }
  }
  const complete = finished(sink, { cleanup: true });
  sink.end();
  await complete;
} finally {
  sink.destroy();
}

console.log(JSON.stringify({ highWaterMark, peakQueuedBytes, drainWaits, received }));
assert.deepEqual(received, expected, "each input byte must appear in order exactly once");
assert.equal(peakQueuedBytes, highWaterMark, "one-byte writes must honor the threshold");
assert.ok(drainWaits > 0, "the producer must have paused at least once");
```

```text
node verify-writable.mjs --keep-writing
node verify-writable.mjs
```

With the first command, the sink eventually receives all 12 bytes in order, but the queue reaches 12 bytes and the threshold assertion fails. The corrected command holds the measured peak at three bytes. Each invocation uses exactly the same chunks and sink.

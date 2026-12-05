# Transfer only the intended packet bytes

Save the following as `transfer-packet.mjs` in a scratch directory. It uses only Node.js built-ins and a locally owned worker. The first and last bytes of the synthetic allocation are outside the packet.

```javascript
import assert from "node:assert/strict";
import { once } from "node:events";
import {
  Worker, isMainThread, isMarkedAsUntransferable, parentPort,
} from "node:worker_threads";

async function verify(directTransfer) {
  const source = Buffer.alloc(5);
  source.set([99, 7, 8, 9, 77]);
  const payload = source.subarray(1, 4);
  const sibling = source.subarray(3, 5);
  const packet = directTransfer ? payload : Uint8Array.from(payload);
  const worker = new Worker(new URL(import.meta.url));

  try {
    const response = once(worker, "message", { signal: AbortSignal.timeout(5_000) });
    worker.postMessage(packet, [packet.buffer]);
    const [observed] = await response;
    const senderSibling = sibling.byteLength === 0 ? [] : Array.from(sibling);
    console.log(JSON.stringify({ ...observed, senderSibling, sentViewBytes: packet.byteLength }));

    assert.deepEqual(observed.bytes, [7, 8, 9]);
    assert.equal(packet.byteLength, 0, "the transferred view must detach");
    assert.deepEqual(senderSibling, [9, 77], "the sender still needs its sibling view");
    assert.deepEqual(Array.from(payload), [7, 8, 9]);
    assert.deepEqual(observed, { bytes: [7, 8, 9], offset: 0, backingBytes: 3, isBuffer: false });

    const pooled = Buffer.allocUnsafe(3).fill(0);
    assert.equal(isMarkedAsUntransferable(pooled.buffer), true);
    assert.throws(() => worker.postMessage(pooled, [pooled.buffer]), { name: "DataCloneError" });
    assert.deepEqual(Array.from(pooled), [0, 0, 0]);
  } finally {
    await worker.terminate();
  }
}

if (isMainThread) {
  await verify(process.argv.includes("--direct-transfer"));
} else {
  parentPort.on("message", (view) => {
    parentPort.postMessage({
      bytes: Array.from(view), offset: view.byteOffset,
      backingBytes: view.buffer.byteLength, isBuffer: Buffer.isBuffer(view),
    });
  });
}
```

Run both commands with Node.js 24.12.0. The first is expected to fail the sender-view assertion. The worker confirms it received `[7, 8, 9]` with offset one and a five-byte backing store. The sender's sibling is already empty. The second run verifies the worker receives an independent three-byte backing store, the sent copy detaches, and the sender still has `[9, 77]`. It also verifies the marked buffer-pool transfer is rejected.

```text
node transfer-packet.mjs --direct-transfer
node transfer-packet.mjs
```

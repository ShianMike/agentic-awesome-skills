# Read a fresh view after a Rust WebAssembly export grows memory

Save the Rust block as `fixture.rs` and the JavaScript block as `check.mjs` in a scratch directory. The fixture uses the stable Rust `wasm32-unknown-unknown` target and Node.js. If the target is missing, run `rustup target add wasm32-unknown-unknown --toolchain stable` first.

Run `rustc +stable --edition 2024 --target wasm32-unknown-unknown --crate-type cdylib -O fixture.rs -o fixture.wasm`, then run `node check.mjs` from the same directory.

```rust
#[unsafe(no_mangle)]
pub extern "C" fn grow_one_page() -> u32 {
    core::arch::wasm32::memory_grow::<0>(1) as u32
}
```

```javascript
import assert from "node:assert/strict";
import { readFile } from "node:fs/promises";

const PAGE = 65_536;
const moduleBytes = await readFile(new URL("./fixture.wasm", import.meta.url));
const { instance } = await WebAssembly.instantiate(moduleBytes, {});
const { memory, grow_one_page: growOnePage } = instance.exports;

function appendPage() {
  const before = memory.buffer.byteLength;
  const previousPages = growOnePage() >>> 0;
  assert.notEqual(previousPages, 0xffff_ffff, "guest could not grow memory");
  assert.equal(previousPages * PAGE, before);
  assert.equal(memory.buffer.byteLength, before + PAGE);
  return before;
}

// Reserve a fresh page for the fixture so the marker is outside the original layout.
const markerOffset = appendPage();
const marker = Uint8Array.of(23, 42, 87);
const cached = new Uint8Array(memory.buffer);
const oldBuffer = cached.buffer;
cached.set(marker, markerOffset);
const saved = cached.slice(markerOffset, markerOffset + marker.length);
const oldLength = cached.byteLength;

const lastPage = appendPage();
assert.equal(lastPage, oldLength);
assert.equal(cached.byteLength, 0);
assert.equal(cached[markerOffset], undefined);

const current = new Uint8Array(memory.buffer);
assert.notEqual(current.buffer, oldBuffer);
assert.equal(current.byteLength, oldLength + PAGE);
assert.deepEqual(current.slice(markerOffset, markerOffset + marker.length), marker);
assert.deepEqual(saved, marker);
assert.equal(current[lastPage], 0);

console.log(JSON.stringify({
  runtime: process.version,
  before: oldLength,
  cached_after: cached.byteLength,
  fresh_after: current.byteLength,
  marker: [...current.subarray(markerOffset, markerOffset + marker.length)],
}));
```

Both grow operations run inside the Rust module. The second leaves the cached view empty, while the fresh view has one extra page and reads the original marker. The copy retained before growth also keeps the marker.

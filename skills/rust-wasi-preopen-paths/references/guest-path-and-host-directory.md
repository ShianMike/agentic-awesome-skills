# Read a host fixture through a WASI guest directory alias

Save the Rust block as `fixture.rs` and the JavaScript block as `check.mjs` in a scratch directory. Install the stable Rust target if needed with `rustup target add wasm32-wasip1 --toolchain stable`.

Run `rustc +stable --edition 2024 --target wasm32-wasip1 fixture.rs -o fixture.wasm` and then `node check.mjs`. Node.js 24.12.0 prints its documented experimental WASI warning before the fixture output.

```rust
use std::{env, fs, process::ExitCode};

fn main() -> ExitCode {
    let Some(path) = env::args_os().nth(1) else {
        return ExitCode::from(2);
    };
    match fs::read_to_string(path) {
        Ok(value) if value == "sample=42\n" => ExitCode::SUCCESS,
        Ok(_) => ExitCode::from(4),
        Err(_) => ExitCode::from(3),
    }
}
```

```javascript
import assert from "node:assert/strict";
import { mkdtemp, readFile, rmdir, unlink, writeFile } from "node:fs/promises";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { WASI } from "node:wasi";

const bytes = await readFile(new URL("./fixture.wasm", import.meta.url));
const module = await WebAssembly.compile(bytes);
assert.ok(WebAssembly.Module.imports(module).some(
  (entry) => entry.module === "wasi_snapshot_preview1",
));

async function runFixture(hostDirectory, guestAlias, guestPath) {
  const wasi = new WASI({
    version: "preview1",
    args: ["fixture", guestPath],
    env: {},
    preopens: { [guestAlias]: hostDirectory },
    returnOnExit: true,
  });
  const instance = await WebAssembly.instantiate(module, wasi.getImportObject());
  return wasi.start(instance);
}

const hostDirectory = await mkdtemp(join(tmpdir(), "wasi-fixture-"));
const hostFile = join(hostDirectory, "input.txt");
try {
  await writeFile(hostFile, "sample=42\n");
  const wrongAlias = await runFixture(hostDirectory, "/fixtures", "/data/input.txt");
  const missingFile = await runFixture(hostDirectory, "/fixtures", "/fixtures/missing.txt");
  const expectedContents = await runFixture(hostDirectory, "/fixtures", "/fixtures/input.txt");
  await writeFile(hostFile, "sample=0\n");
  const wrongContents = await runFixture(hostDirectory, "/fixtures", "/fixtures/input.txt");

  assert.deepEqual(
    { wrongAlias, missingFile, expectedContents, wrongContents },
    { wrongAlias: 3, missingFile: 3, expectedContents: 0, wrongContents: 4 },
  );
  console.log(JSON.stringify({ wrongAlias, missingFile, expectedContents, wrongContents }));
} finally {
  await unlink(hostFile).catch((error) => {
    if (error.code !== "ENOENT") throw error;
  });
  await rmdir(hostDirectory);
}
```

The host file exists throughout the first three runs. The stale `/data` path fails, and opening a missing file under the correct alias also fails. The correct path reads the expected marker. Replacing the marker gives a separate exit code, which proves the success case checked contents as well as opening the file.

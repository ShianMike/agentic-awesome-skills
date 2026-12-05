# Kill an inclusive-threshold mutant

Use a fresh scratch project with Node.js 24 and StrykerJS core 10.1.1. Save the following as `package.json` and install the pinned development dependency in that directory with `npm install --ignore-scripts --no-audit --no-fund`.

```json
{
  "name": "stryker-boundary-fixture",
  "private": true,
  "devDependencies": { "@stryker-mutator/core": "10.1.1" }
}
```

Save as `stryker.config.json`.

```json
{
  "mutate": ["threshold.mjs"],
  "testRunner": "command",
  "commandRunner": { "command": "node --test threshold.test.mjs" },
  "coverageAnalysis": "off",
  "concurrency": 1,
  "reporters": ["json"],
  "jsonReporter": { "fileName": "mutation.json" }
}
```

Save as `threshold.mjs`.

```javascript
export function qualifies(points, minimum) {
  return points >= minimum;
}
```

Save as `threshold.test.mjs`.

```javascript
import assert from "node:assert/strict";
import { test } from "node:test";
import { qualifies } from "./threshold.mjs";

test("separates points below and above the minimum", () => {
  assert.equal(qualifies(9, 10), false);
  assert.equal(qualifies(11, 10), true);
});
```

Save the report assertion as `verify-mutant.mjs`.

```javascript
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";

const expected = process.argv[2];
assert.ok(["Survived", "Killed"].includes(expected));
const report = JSON.parse(readFileSync("mutation.json", "utf8"));
const matches = report.files["threshold.mjs"].mutants.filter((mutation) =>
  mutation.replacement.replace(/\s/g, "") === "points>minimum"
);
assert.equal(matches.length, 1, "identify the exact inclusive-to-exclusive change");
const [{ status, replacement }] = matches;
console.log(JSON.stringify({ status, replacement }));
assert.equal(status, expected);
```

Run the baseline. Both original test assertions pass, and the exact exclusive operator change survives. The mutation run can exit successfully with survivors.

```text
node --test threshold.test.mjs
npm exec -- stryker run
node verify-mutant.mjs Survived
```

Append the following test to `threshold.test.mjs`. The public contract accepts points exactly at the minimum.

```javascript
test("includes the exact minimum", () => {
  assert.equal(qualifies(10, 10), true);
});
```

Run the focused comparison again with the same configuration. Both regular tests must pass. The selected `points > minimum` mutant must now be `Killed` in the JSON report.

```text
node --test threshold.test.mjs
npm exec -- stryker run
node verify-mutant.mjs Killed
```

# Verify a Minor-Unit Split

Save the JavaScript block as `verify_split.mjs` in a disposable folder. Use a Node.js runtime with BigInt and the built-in assertions. Both modes use the same declared total or weights where they compare outcomes.

```console
node verify_split.mjs round-lines
node verify_split.mjs allocate
```

The first mode is expected to exit 1 after printing a 99-unit allocation for a 100-unit total. The second should exit 0 and print the reconciled allocation and tested boundaries.

```javascript
import assert from "node:assert/strict";

function sum(values) {
  return values.reduce((total, value) => total + value, 0n);
}

function allocate(total, lines) {
  if (typeof total !== "bigint") throw new TypeError("Expected a BigInt total");

  const ids = new Set();
  for (const { id, weight } of lines) {
    if (typeof id !== "string" || id.length === 0 || ids.has(id)) {
      throw new RangeError("Line IDs must be nonempty and unique");
    }
    if (typeof weight !== "bigint" || weight < 0n) {
      throw new RangeError("Weights must be nonnegative BigInts");
    }
    ids.add(id);
  }

  const denominator = sum(lines.map(({ weight }) => weight));
  if (denominator === 0n) throw new RangeError("A positive weight is required");

  const sign = total < 0n ? -1n : 1n;
  const magnitude = total * sign;
  const shares = lines.map(({ id, weight }) => {
    const product = magnitude * weight;
    return { id, units: product / denominator, remainder: product % denominator };
  });
  let left = magnitude - sum(shares.map(({ units }) => units));
  const ranked = shares.filter(({ remainder }) => remainder > 0n);
  ranked.sort((a, b) => {
    if (a.remainder !== b.remainder) return a.remainder > b.remainder ? -1 : 1;
    return a.id < b.id ? -1 : 1;
  });
  for (const share of ranked) {
    if (left === 0n) break;
    share.units += 1n;
    left -= 1n;
  }
  assert.equal(left, 0n);
  return new Map(shares.map(({ id, units }) => [id, units * sign]));
}

function verifyQuotas(total, lines) {
  const shares = allocate(total, lines);
  const magnitude = total < 0n ? -total : total;
  const weights = sum(lines.map(({ weight }) => weight));
  assert.equal(sum([...shares.values()]), total);
  for (const { id, weight } of lines) {
    const units = shares.get(id);
    if (weight === 0n) assert.equal(units, 0n);
    assert.ok(total < 0n ? units <= 0n : units >= 0n);
    const product = magnitude * weight;
    const floor = product / weights;
    const ceiling = floor + (product % weights === 0n ? 0n : 1n);
    const allocatedMagnitude = units < 0n ? -units : units;
    assert.ok(allocatedMagnitude >= floor && allocatedMagnitude <= ceiling);
  }
  assert.deepEqual(allocate(total, [...lines].reverse()), shares);
  return shares;
}

const equal = [
  { id: "A", weight: 1n },
  { id: "B", weight: 1n },
  { id: "C", weight: 1n },
];
const mode = process.argv[2];
if (mode === "round-lines") {
  const total = 100n;
  const denominator = sum(equal.map(({ weight }) => weight));
  const rounded = equal.map(({ weight }) => (2n * total * weight + denominator) / (2n * denominator));
  const observed = sum(rounded);
  console.log(`round-lines: shares=${rounded.join(",")}, sum=${observed}, total=${total}`);
  assert.equal(observed, total, "Independently rounded rows must reconcile");
} else if (mode === "allocate") {
  const original = verifyQuotas(100n, equal);
  assert.deepEqual(original, new Map([["A", 34n], ["B", 33n], ["C", 33n]]));
  assert.deepEqual(verifyQuotas(2n, equal), new Map([["A", 1n], ["B", 1n], ["C", 0n]]));
  const reversal = verifyQuotas(-100n, equal);
  for (const [id, amount] of original) assert.equal(reversal.get(id), -amount);

  const weighted = [
    { id: "C", weight: 0n },
    { id: "A", weight: 2n },
    { id: "D", weight: 3n },
    { id: "B", weight: 1n },
  ];
  assert.deepEqual(verifyQuotas(8n, weighted), new Map([["A", 3n], ["B", 1n], ["C", 0n], ["D", 4n]]));
  assert.deepEqual(verifyQuotas(0n, equal), new Map([["A", 0n], ["B", 0n], ["C", 0n]]));
  const large = 9_007_199_254_740_993n;
  verifyQuotas(large, weighted);
  verifyQuotas(100n, [{ id: "A", weight: large }, { id: "B", weight: large + 1n }]);
  assert.throws(() => allocate(100, equal), /BigInt total/);
  assert.throws(() => allocate(100n, [equal[0], equal[0]]), /unique/);
  assert.throws(() => allocate(100n, [{ id: "A", weight: -1n }]), /nonnegative/);
  assert.throws(() => allocate(100n, [{ id: "A", weight: 0n }]), /positive weight/);
  console.log(`allocate: shares=${[...original.values()].join(",")}, sum=100`);
  console.log("Verified weighted shares, ties, reversal, large integers, zero and invalid inputs");
} else {
  throw new Error("Choose round-lines or allocate");
}
```

In the fixture the tie-break compares stable ASCII IDs. In production, align the ordering across services and preserve historical allocations for reversals. The assertions exercise the arithmetic in one runtime and make no claims about the provider's rounding rules or downstream storage.

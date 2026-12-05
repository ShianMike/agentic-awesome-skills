# Observe a missed Yjs update

In a disposable directory, install `yjs@13.6.33` with `npm install --ignore-scripts --no-audit --no-fund yjs@13.6.33`. Save the following program as `verify_yjs_update.cjs` in that directory. It sends updates directly between two documents.

```javascript
const assert = require("node:assert/strict");
const Y = require("yjs");

const mode = process.argv[2];
assert.ok(["mutate", "replace", "shared"].includes(mode));

const author = new Y.Doc();
const peer = new Y.Doc();
const authorCards = author.getMap("cards");
const peerCards = peer.getMap("cards");
const before = { title: "Draft", status: "todo" };
const after = { title: "Ready", status: "todo" };

if (mode === "shared") {
  const card = new Y.Map();
  card.set("title", before.title);
  card.set("status", before.status);
  authorCards.set("selected", card);
} else {
  authorCards.set("selected", { ...before });
}

function readCard(cards) {
  const value = cards.get("selected");
  return value instanceof Y.Map ? value.toJSON() : value;
}

Y.applyUpdate(peer, Y.encodeStateAsUpdate(author));
assert.deepEqual(readCard(peerCards), before);

let updateCount = 0;
author.on("update", (update) => {
  updateCount += 1;
  Y.applyUpdate(peer, update);
});

const card = authorCards.get("selected");
author.transact(() => {
  if (mode === "mutate") {
    card.title = after.title;
  } else if (mode === "replace") {
    authorCards.set("selected", { ...card, title: after.title });
  } else {
    card.set("title", after.title);
  }
});

const local = readCard(authorCards);
const remote = readCard(peerCards);
console.log(JSON.stringify({ mode, updateCount, local, remote }));
author.destroy();
peer.destroy();

assert.deepEqual(local, after);
assert.deepEqual(remote, after);
assert.equal(updateCount, 1);
```

```powershell
node verify_yjs_update.cjs mutate
node verify_yjs_update.cjs replace
node verify_yjs_update.cjs shared
```

- `mutate` exits 1. The local title is Ready, the peer title remains Draft, and the source observed zero updates.
- `replace` and `shared` exit 0. Each produces one update and both peers retain title Ready and status todo.

# Reproduce a stale refill after a committed update

A cache miss reads revision 1 and pauses before publishing it. A separate SQLite connection commits revision 2, and the writer invalidates the cache. The test then releases the old miss and checks what a new reader sees.

Save the Python block as `verify_stale_refill.py`. Run each command in a fresh scratch directory with CPython. The fixture uses the standard library and only creates a SQLite database named for the selected case alongside the script.

```text
python verify_stale_refill.py baseline
python verify_stale_refill.py fenced
```

```python
import argparse
import json
import platform
import sqlite3
from concurrent.futures import ThreadPoolExecutor
from contextlib import closing
from pathlib import Path
from threading import Event, Lock


WAIT_SECONDS = 5


class RecordCache:
    def __init__(self, path, check_generation):
        self.path = path
        self.check_generation = check_generation
        self.lock = Lock()
        self.cached = None
        self.generation = 0
        self.rejected_fills = 0

    def read_store(self):
        with closing(sqlite3.connect(self.path, timeout=WAIT_SECONDS)) as connection:
            return connection.execute("select revision from record where id = 1").fetchone()[0]

    def read(self, before_first_fill=None):
        for attempt in range(3):
            with self.lock:
                if self.cached is not None:
                    return self.cached
                observed_generation = self.generation
            revision = self.read_store()
            if attempt == 0 and before_first_fill is not None:
                before_first_fill(revision)
            with self.lock:
                if self.check_generation and observed_generation != self.generation:
                    self.rejected_fills += 1
                    continue
                self.cached = revision
                return revision
        # Heavy contention can exhaust the retries. Skip the cache in that case.
        return self.read_store()

    def write(self, revision):
        with closing(sqlite3.connect(self.path, timeout=WAIT_SECONDS)) as connection:
            with connection:
                connection.execute("update record set revision = ? where id = 1", (revision,))
        with self.lock:
            self.generation += 1
            self.cached = None


def seed(path):
    if path.exists():
        raise FileExistsError(f"use a fresh scratch database: {path}")
    with closing(sqlite3.connect(path)) as connection:
        with connection:
            connection.execute("create table record (id integer primary key, revision integer)")
            connection.execute("insert into record values (1, 1)")


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("mode", choices=("baseline", "fenced"))
    mode = parser.parse_args().mode
    path = Path(__file__).with_name(f"stale-refill-{mode}.sqlite")
    seed(path)
    cache = RecordCache(path, check_generation=mode == "fenced")
    old_read = Event()
    release_fill = Event()

    def pause_refill(revision):
        if revision != 1:
            raise AssertionError(f"expected old snapshot 1, read {revision}")
        old_read.set()
        if not release_fill.wait(WAIT_SECONDS):
            raise TimeoutError("the writer did not release the fill")

    with ThreadPoolExecutor(max_workers=1) as readers:
        slow = readers.submit(cache.read, pause_refill)
        try:
            if not old_read.wait(WAIT_SECONDS):
                raise TimeoutError("the cache miss did not reach the refill barrier")
            cache.write(2)
            if cache.read_store() != 2:
                raise AssertionError("the store did not commit revision 2")
        finally:
            release_fill.set()
        overlap_result = slow.result(timeout=WAIT_SECONDS)

    observation = {
        "python": platform.python_version(),
        "sqlite": sqlite3.sqlite_version,
        "store": cache.read_store(),
        "overlapping_read": overlap_result,
        "later_read": cache.read(),
        "rejected_fills": cache.rejected_fills,
    }
    print(json.dumps(observation))
    return int(observation != {
        "python": platform.python_version(),
        "sqlite": sqlite3.sqlite_version,
        "store": 2, "overlapping_read": 2, "later_read": 2, "rejected_fills": 1,
    })


if __name__ == "__main__":
    raise SystemExit(main())
```

The baseline exits 1. The database has revision 2, but both the overlapping read and the next read return 1. The fenced mode exits 0. The old fill is rejected once, the overlapping request reloads, and the next caller receives revision 2.

The SQLite read connection closes before the writer commits. The fixture isolates the application cache race and leaves both databases in the scratch directory for inspection. It does not model cross-process cache transactions, incomplete invalidation delivery, or a stale origin replica.

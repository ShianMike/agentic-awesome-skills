# Replay an export request after a lost response

Use Python 3.11 and a writable scratch directory. Save as `verify_write_replay.py`. The example records synthetic export jobs and performs no export.

```python
import argparse
import json
import sqlite3
import tempfile
from contextlib import closing
from pathlib import Path

parser = argparse.ArgumentParser()
parser.add_argument("mode", choices=("no-replay", "transactional"))
mode = parser.parse_args().mode
path = Path(tempfile.mkdtemp(prefix="write-replay-", dir=".")) / "exports.db"


class ChangedRequest(Exception):
    pass


class InterruptedWrite(Exception):
    pass


with closing(sqlite3.connect(path)) as db:
    db.executescript("""
      CREATE TABLE jobs (id INTEGER PRIMARY KEY, actor TEXT NOT NULL, report TEXT NOT NULL);
      CREATE TABLE replays (
        actor TEXT NOT NULL, token TEXT NOT NULL, payload TEXT NOT NULL, job_id INTEGER NOT NULL,
        PRIMARY KEY (actor, token)
      );
    """)


def submit(actor, token, report, *, fail_before_commit=False):
    payload = json.dumps({"report": report}, sort_keys=True, separators=(",", ":"))
    with closing(sqlite3.connect(path)) as db, db:
        db.execute("BEGIN IMMEDIATE")
        if mode == "transactional":
            replay = db.execute(
                "SELECT payload, job_id FROM replays WHERE actor = ? AND token = ?",
                (actor, token),
            ).fetchone()
            if replay is not None:
                if replay[0] != payload:
                    raise ChangedRequest("The operation key belongs to different inputs")
                return replay[1]
        job_id = db.execute(
            "INSERT INTO jobs (actor, report) VALUES (?, ?)", (actor, report)
        ).lastrowid
        if mode == "transactional":
            db.execute(
                "INSERT INTO replays VALUES (?, ?, ?, ?)", (actor, token, payload, job_id)
            )
        if fail_before_commit:
            raise InterruptedWrite()
        return job_id


def counts():
    with closing(sqlite3.connect(path)) as db:
        jobs = db.execute("SELECT count(*) FROM jobs").fetchone()[0]
        replays = db.execute("SELECT count(*) FROM replays").fetchone()[0]
    return jobs, replays


rolled_back = None
try:
    submit("editor-a", "request-1", "monthly", fail_before_commit=True)
except InterruptedWrite:
    rolled_back = counts()

# Record the test oracle, then simulate losing the successful response.
committed_id = submit("editor-a", "request-1", "monthly")
retry_id = submit("editor-a", "request-1", "monthly")
after_retry = counts()
try:
    submit("editor-a", "request-1", "weekly")
except ChangedRequest:
    changed_payload = "conflict"
else:
    changed_payload = "accepted"
after_changed = counts()
other_actor = submit("editor-b", "request-1", "weekly")

print(json.dumps({
    "mode": mode, "sqlite": sqlite3.sqlite_version, "rollback": rolled_back,
    "original": committed_id, "retry": retry_id, "after_retry": after_retry,
    "changed": changed_payload, "after_changed": after_changed, "other_actor": other_actor,
}))
assert rolled_back == (0, 0)
assert retry_id == committed_id and after_retry == (1, 1), "Retry created a duplicate job"
assert changed_payload == "conflict" and after_changed == after_retry
assert other_actor != committed_id and counts() == (2, 2)
```

```powershell
python verify_write_replay.py no-replay
python verify_write_replay.py transactional
```

- `no-replay` exits 1. Dropping the first response and repeating the same input creates a second job.
- `transactional` exits 0. A pre-commit interruption rolls back both records. The retry returns the original job, a changed request conflicts, and another caller can use the same token.

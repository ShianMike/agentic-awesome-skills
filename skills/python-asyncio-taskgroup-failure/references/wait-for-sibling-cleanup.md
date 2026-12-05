# Wait for sibling cleanup after a failure

Save as `verify_group.py` in a Python 3.11 or later scratch directory. A sibling records whether it commits a synthetic result. The events reliably order startup, child failure, and when the sibling would otherwise publish.

```python
import argparse
import asyncio
import json


class InvalidPayload(Exception):
    pass


async def verify(use_gather):
    started = asyncio.Event()
    release = asyncio.Event()
    trace = []

    async def sibling():
        started.set()
        try:
            await release.wait()
            trace.append("late-result")
        finally:
            trace.append("sibling-cleanup")

    async def fail():
        await started.wait()
        trace.append("child-failed")
        raise InvalidPayload("synthetic failure")

    if use_gather:
        pending = asyncio.create_task(sibling())
        try:
            await asyncio.gather(pending, fail())
        except InvalidPayload:
            trace.append("caller-observed-error")
            done_at_error = pending.done()
        finally:
            release.set()
            await pending
    else:
        try:
            async with asyncio.TaskGroup() as group:
                pending = group.create_task(sibling())
                group.create_task(fail())
        except* InvalidPayload as errors:
            assert len(errors.exceptions) == 1
            trace.append("caller-observed-error")
            done_at_error = pending.done()

    result = {"done_at_error": done_at_error, "cancelled": pending.cancelled(), "trace": trace}
    print(json.dumps(result), flush=True)
    assert result == {
        "done_at_error": True,
        "cancelled": True,
        "trace": ["child-failed", "sibling-cleanup", "caller-observed-error"],
    }, "sibling must finish cleanup before the caller handles failure"


async def main(use_gather):
    await asyncio.wait_for(verify(use_gather), timeout=5)


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--gather", action="store_true")
    options = parser.parse_args()
    asyncio.run(main(options.gather))
```

```text
python verify_group.py --gather
python verify_group.py
```

The first run should fail the assertion. The caller sees the error while the sibling is pending. The fixture then lets that task record `late-result` and waits for cleanup. The second run should pass. The group has already cancelled the sibling and waited for its `finally` before the caller sees the exception group.

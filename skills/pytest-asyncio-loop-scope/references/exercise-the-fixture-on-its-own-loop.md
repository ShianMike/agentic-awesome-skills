# Exercise the fixture on its own loop

Use a scratch Python environment with pytest 9.2.0 and pytest-asyncio 1.4.1. Save this configuration as `pytest.ini`. The explicit defaults make the failure independent of changes in plugin defaults.

```ini
[pytest]
asyncio_mode = strict
asyncio_default_fixture_loop_scope = function
asyncio_default_test_loop_scope = function
```

Save the next block as `test_loop_owner.py` in the same scratch directory. `service` creates a resource once per module. Its request deliberately awaits a pending future, which can only run on that resource's owning loop.

```python
import asyncio

import pytest
import pytest_asyncio


pytestmark = pytest.mark.asyncio(loop_scope="module")


class Service:
    def __init__(self):
        self.owner = asyncio.get_running_loop()
        self.requests = []

    async def request(self, item):
        future = self.owner.create_future()
        callback = self.owner.call_soon(future.set_result, item.upper())
        try:
            answer = await future
            self.requests.append(item)
            return answer
        finally:
            callback.cancel()
            if not future.done():
                future.cancel()


@pytest_asyncio.fixture(scope="module", loop_scope="module")
async def service():
    instance = Service()
    yield instance
    assert asyncio.get_running_loop() is instance.owner
    assert len(instance.requests) == len(set(instance.requests))


async def test_alpha(service):
    assert await service.request("alpha") == "ALPHA"
    assert "alpha" in service.requests


async def test_beta(service):
    assert await service.request("beta") == "BETA"
    assert "beta" in service.requests
```

For the failing comparison, replace the `pytestmark` assignment in a separate scratch copy with `pytestmark = pytest.mark.asyncio`. The tests use function-scoped loops and both attempts to await the module loop's future fail. Run the same command with the original assignment restored. Both requests finish independently and teardown verifies its owning loop. The fixture's module caching scope stays the same.

```text
python -m pytest -p no:cacheprovider -q -c pytest.ini test_loop_owner.py --junitxml=result.xml
```

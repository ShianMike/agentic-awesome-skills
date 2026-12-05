# Validate a UUID at the raw JSON boundary

Save as `verify_strict_input.py` in a local test environment with Pydantic 2.14.4. The fixture compares strict validation at a raw JSON boundary and after a generic JSON decode.

```python
import argparse
import json
from uuid import UUID

from pydantic import BaseModel, ConfigDict, ValidationError


IDENTIFIER = "12345678-1234-4234-9234-123456789abc"
VALID = {"job_id": IDENTIFIER, "attempts": 2}


class Job(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")
    job_id: UUID
    attempts: int


def error_types(operation):
    try:
        operation()
    except ValidationError as error:
        return {
            (tuple(entry["loc"]), entry["type"])
            for entry in error.errors(include_input=False, include_url=False)
        }
    raise AssertionError("this input must fail validation")


def verify(decode_first):
    raw = json.dumps(VALID)
    try:
        job = Job.model_validate(json.loads(raw)) if decode_first else Job.model_validate_json(raw)
    except ValidationError as error:
        problems = error.errors(include_input=False, include_url=False)
        print(json.dumps({"accepted": False, "errors": [p["type"] for p in problems]}), flush=True)
        raise AssertionError("valid JSON must yield a typed job") from error

    assert job.job_id == UUID(IDENTIFIER)
    assert type(job.attempts) is int and job.attempts == 2
    assert Job.model_validate({"job_id": UUID(IDENTIFIER), "attempts": 2}) == job
    assert error_types(lambda: Job.model_validate(VALID)) == {(('job_id',), 'is_instance_of')}
    assert error_types(lambda: Job.model_validate_json(json.dumps(VALID | {"attempts": "2"}))) == {
        (("attempts",), "int_type"),
    }
    assert error_types(lambda: Job.model_validate_json(json.dumps(VALID | {"job_id": "bad"}))) == {
        (("job_id",), "uuid_parsing"),
    }
    assert error_types(lambda: Job.model_validate_json(json.dumps(VALID | {"other": 1}))) == {
        (("other",), "extra_forbidden"),
    }
    print(json.dumps({"accepted": True, "uuid_type": type(job.job_id).__name__,
                      "attempts_type": type(job.attempts).__name__, "rejected_cases": 4}), flush=True)


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--decode-first", action="store_true")
    options = parser.parse_args()
    verify(options.decode_first)
```

```text
python verify_strict_input.py --decode-first
python verify_strict_input.py
```

The first mode rejects a valid wire UUID as a Python string and fails. The second accepts the raw JSON, preserves the typed Python route, and verifies four rejected cases including a quoted attempt count and an extra field.

# Reset a stored scalar to zero

Use Python 3.11 and install `protobuf==7.36.2` in an isolated environment. Save the fixture as `verify_patch_presence.py`. It declares one descriptor equivalent to `uint32 limit = 1;` or `optional uint32 limit = 1;` in proto3.

```python
import argparse
import json

from google.protobuf import descriptor_pb2, descriptor_pool, json_format, message_factory

parser = argparse.ArgumentParser()
parser.add_argument("mode", choices=("implicit", "explicit"))
mode = parser.parse_args().mode

schema = descriptor_pb2.FileDescriptorProto(
    name="settings.proto", package="fixture", syntax="proto3"
)
settings = schema.message_type.add(name="Settings")
limit = settings.field.add(
    name="limit",
    number=1,
    label=descriptor_pb2.FieldDescriptorProto.LABEL_OPTIONAL,
    type=descriptor_pb2.FieldDescriptorProto.TYPE_UINT32,
)
if mode == "explicit":
    settings.oneof_decl.add(name="_limit")
    limit.oneof_index = 0
    limit.proto3_optional = True

pool = descriptor_pool.DescriptorPool()
pool.Add(schema)
Settings = message_factory.GetMessageClass(pool.FindMessageTypeByName("fixture.Settings"))

cases = {"omitted": {}, "zero": {"limit": 0}, "null": {"limit": None}, "nonzero": {"limit": 4}}
observed = {}
for label, payload in cases.items():
    current = Settings(limit=9)
    patch = json_format.Parse(json.dumps(payload), Settings())
    current.MergeFrom(patch)
    observed[label] = {
        "value": current.limit,
        "patch_hex": patch.SerializeToString().hex(),
        "patch_has_limit": patch.HasField("limit") if mode == "explicit" else None,
    }

print(json.dumps({"mode": mode, "observed": observed}))
assert {label: result["value"] for label, result in observed.items()} == {
    "omitted": 9,
    "zero": 0,
    "null": 9,
    "nonzero": 4,
}, "The merge did not preserve the client's reset intent"
assert observed["zero"]["patch_hex"] == "0800"
assert observed["zero"]["patch_has_limit"] is True
assert observed["omitted"]["patch_has_limit"] is False
assert observed["null"]["patch_has_limit"] is False
```

```powershell
python verify_patch_presence.py implicit
python verify_patch_presence.py explicit
```

- `implicit` exits 1. Omission, null and zero all produce empty binary patches. The stored value remains 9 for all three.
- `explicit` exits 0. An explicit zero has presence, encodes as `0800` and replaces the stored value with 0. Omission and null still keep 9. Both modes accept a nonzero value of 4.

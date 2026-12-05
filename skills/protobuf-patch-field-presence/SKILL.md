---
name: protobuf-patch-field-presence
description: Fix Protobuf patches that silently ignore explicit defaults. Verify omission, zero and ProtoJSON null across parse and merge.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [protobuf, protojson, python, field-mask, compatibility]
---

# Protobuf patch field presence

Define which fields a patch updates and how a caller can reset a stored value. A proto3 scalar with implicit presence loses the distinction between omitted and explicitly set to its default.

## When to Use

- Requests can set a numeric field to a nonzero value but cannot reset it to zero.
- A patch sets `false` or an empty string and the server keeps the previous value.
- ProtoJSON clients send `null` and the API's clearing behavior is unclear.

## Prerequisites

- The service's actual `.proto`, deployed runtime versions, and the handler's patch logic.
- The request formats and old clients or relays that may parse and reserialize it.
- A decision about omission, explicit defaults, reset, and presence clearing for the fields involved.

## 1. Trace the patch through each representation

1. Write down the expected transition from a nondefault stored value for omission, a nondefault assignment, an explicit default and JSON null.
2. Inspect the schema and generated presence accessors. In proto3 an implicit scalar reads as its default when absent. An `optional` scalar can expose a presence check separately from its value.
3. Follow the request through ProtoJSON or binary parsing, intermediary mappings and the update handler. Run the case through the actual merge or field-mask code path.

## 2. Preserve reset intent

- When present fields define the patch, use explicit presence for the affected scalar and apply only fields that are present. A merge from an explicitly present zero can set zero.
- When the API uses an update mask, let the mask select updated fields. Apply the selected value even when it equals the default, subject to the API's validation and reset contract.
- On a newly parsed ordinary scalar field, ProtoJSON null leaves the field unset. Define a separate clear operation or mask convention if your API requires clearing presence. Some well-known types have special JSON mappings.
- If a field gains explicit presence, keep its field number and compatible type. Test older components that parse and reserialize requests, which can drop an explicitly encoded default from an implicit field.

## 3. Verify the transition and the wire representation

- Seed nondefault stored data for each independent case. Assert both the final field value and presence where supported.
- Check the wire payload or request at an intermediate boundary so you can locate where intent disappeared. Include binary and ProtoJSON checks for systems that support both.
- Exercise old and new callers and the real storage update before declaring a migration compatible.

## Example

[Reset a stored scalar to zero](references/verify-explicit-defaults-in-patches.md) compares two proto3 schemas in the Python runtime and verifies the serialized patch and resulting value for four JSON inputs.

## Limitations

- The fixture uses dynamic Python descriptors and a single scalar. It does not cover code generation, other languages, relays, well-known types, masks, storage operations or network transport.
- Repeated values, maps and child messages have their own merge semantics. Verify them separately when they are part of a patch.

## Safety and Side Effects

The fixture creates synthetic messages only. Changes to schema or update semantics can affect deployed clients and stored data. Use an isolated integration environment before applying such changes to an existing service.

## Related Skills and Documentation

- [gRPC Golang](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/grpc-golang/SKILL.md) for service and Protobuf contract design.
- [Protobuf field presence and merging](https://protobuf.dev/programming-guides/field_presence/#considerations-for-merging) for explicit defaults and mask-based patching.
- [ProtoJSON format](https://protobuf.dev/programming-guides/json/#null-values) for `null` and presence handling.

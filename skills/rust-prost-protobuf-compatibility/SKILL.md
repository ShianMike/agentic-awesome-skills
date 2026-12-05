---
name: rust-prost-protobuf-compatibility
description: "Use when a Rust Prost relay silently drops Protobuf fields, an optional zero becomes absent, or mixed-version binary round trips need validation."
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-01"
author: ShianMike
tags: [rust, prost, protobuf, schema-evolution, field-presence, compatibility]
---

# Rust Prost Protobuf Compatibility

## When to Use

- A newer Protobuf sender feeds an older Rust relay before the message reaches a newer consumer.
- The relay successfully decodes a message and the downstream consumer later sees an absent field.
- A rollout needs to distinguish an explicitly set scalar default from a field that was never set.

## Prerequisites

- Identify each sender, relay, storage layer, and consumer. Record their schema versions, runtime library versions, and whether each hop forwards payloads or reconstructs messages.
- Inspect the field numbers and presence rules in the actual `.proto` files and generated code. The fixture uses two local Prost 0.14.6 message types.
- Collect synthetic fixtures for absent, explicitly default-valued, and nondefault values.

## 1. Trace the binary payload through older code

1. Run a new-writer to old-reader test and assert the fields the old reader knows.
2. Run the separate end-to-end path from new writer through old relay to new reader. Prost-derived message types skip unknown wire fields on decode. Re-encoding the decoded type cannot restore them.
3. Treat explicit presence as part of the contract. A proto3 `optional uint32` maps to `Option<u32>` in Prost, so `None` and `Some(0)` represent different application states.

```proto
syntax = "proto3";

message Job {
  string topic = 1;
  optional uint32 ttl_secs = 2;
}
```

## 2. Choose a relay strategy based on its job

1. For a relay that only forwards a payload, retain and forward the original binary message bytes. Decoding a view for inspection does not require using that decoded view for the outgoing body. Preserve any framing and transport checks.
2. For a relay that must rewrite a message, update its schema before enabling fields it must retain. For multiple future versions, choose a representation with a verified unknown-field preservation mechanism or an intentionally opaque extension payload.
3. Keep field numbers stable and reserve removed numbers and names. A schema compatibility check helps prevent number reuse and wire-type changes. It cannot show which fields an intermediate runtime preserves.

## 3. Verify rollout behavior at every relevant hop

1. Decode forwarded bytes using the new schema and compare presence and values, including explicit zero. Assert that old readers still understand their original fields.
2. For unchanged forwarding, check byte equality as well. For a rewrite, assert the intended changes and every value that must survive. Binary encoders need not preserve byte-for-byte layout for equivalent messages.
3. Test any field-by-field mapping or ProtoJSON bridge independently. Record all untested languages and runtimes when reporting compatibility.

## Example

Run the [old-relay round-trip fixture](references/unknown-field-relay-round-trip.md). It compares decode-and-re-encode, byte-preserving forwarding, and a V2-aware rewrite for three presence states.

## Limitations

- The example uses bare Protobuf binary payloads and manually derived Prost types. It leaves protoc, gRPC framing, ProtoJSON, code generation settings, and other language runtimes untested.
- A V2-aware rewrite preserves fields it knows. It can still discard fields introduced by a later schema.

## Safety and Side Effects

- The example encodes only synthetic in-memory messages. Cargo writes a local lockfile and build artifacts in the scratch project.
- Production relay updates affect what downstream consumers receive. Validate old and new payloads in a disposable integration environment before a rollout.

## Related Skills and Documentation

- For service implementations and schema tooling in Go, see [gRPC Golang](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/grpc-golang/SKILL.md).
- For provider and consumer coverage, see [API Contract Testing](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/api-contract-testing/SKILL.md).
- See the [Prost Message API](https://docs.rs/prost/latest/prost/trait.Message.html), [Protobuf field presence](https://protobuf.dev/programming-guides/field_presence/), and [proto3 message evolution](https://protobuf.dev/programming-guides/proto3/#updating).

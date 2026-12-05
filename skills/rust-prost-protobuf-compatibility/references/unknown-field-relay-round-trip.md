# Verify an older Prost relay preserves new fields

Save the blocks as `Cargo.toml` and `src/main.rs` in a scratch directory. With dependencies in the local Cargo cache, run `cargo generate-lockfile --offline` and `cargo run --locked --offline`. If necessary, `cargo fetch` reads dependencies from the trusted registry before the offline run.

The two Rust types stand in for generated proto3 bindings. Both recognize `topic` at tag 1. Only V2 recognizes the optional `ttl_secs` at tag 2.

```toml
[package]
name = "prost-protobuf-relay-check"
version = "0.1.0"
edition = "2024"

[dependencies]
prost = "=0.14.6"
```

```rust
use prost::Message;

#[derive(Clone, PartialEq, Message)]
struct JobV1 {
    #[prost(string, tag = "1")]
    topic: String,
}

#[derive(Clone, PartialEq, Message)]
struct JobV2 {
    #[prost(string, tag = "1")]
    topic: String,
    #[prost(uint32, optional, tag = "2")]
    ttl_secs: Option<u32>,
}

fn forward_original(payload: Vec<u8>) -> Result<Vec<u8>, prost::DecodeError> {
    JobV1::decode(payload.as_slice())?;
    Ok(payload)
}

fn main() -> Result<(), prost::DecodeError> {
    for ttl_secs in [None, Some(0), Some(15)] {
        let outgoing = JobV2 { topic: "weather".into(), ttl_secs };
        let original = outgoing.encode_to_vec();
        let old_view = JobV1::decode(original.as_slice())?;
        assert_eq!(old_view.topic, outgoing.topic);

        let rewritten_by_v1 = JobV2::decode(old_view.encode_to_vec().as_slice())?;
        assert_eq!(rewritten_by_v1.topic, outgoing.topic);
        assert_eq!(rewritten_by_v1.ttl_secs, None);
        if ttl_secs.is_some() {
            assert_ne!(rewritten_by_v1.ttl_secs, ttl_secs);
        }

        let forwarded = forward_original(original.clone())?;
        assert_eq!(forwarded, original);
        let received = JobV2::decode(forwarded.as_slice())?;
        assert_eq!(received, outgoing);

        let mut known_v2 = JobV2::decode(original.as_slice())?;
        known_v2.topic = "weather-reviewed".into();
        let rewritten_by_v2 = JobV2::decode(known_v2.encode_to_vec().as_slice())?;
        assert_eq!(rewritten_by_v2.topic, "weather-reviewed");
        assert_eq!(rewritten_by_v2.ttl_secs, ttl_secs);

        println!(
            "sent={ttl_secs:?} old={:?} forwarded={:?} updated={:?}",
            rewritten_by_v1.ttl_secs, received.ttl_secs, rewritten_by_v2.ttl_secs
        );
    }
    Ok(())
}
```

For `None`, all three paths return an absent field. In the positive presence cases the old rewrite loses both `Some(0)` and `Some(15)`. Forwarding the original bytes preserves each state, and a V2 rewrite can change the topic while keeping the known field.

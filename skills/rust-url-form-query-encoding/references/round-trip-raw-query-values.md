# Round-trip raw query values

The filter value is `north + south & #東京 %20`. The URL starts with `view=compact` and the helper appends two tag values. The example ran on Windows with Rust 1.99.1 and url 2.5.9.

## Create a scratch crate

Save the manifest as `Cargo.toml`.

```toml
[package]
name = "url-form-query-example"
version = "0.1.0"
edition = "2021"

[dependencies]
url = "=2.5.9"
```

Save the source as `src/main.rs`.

```rust
use url::Url;

fn build_url(raw_tag: &str) -> Result<Url, url::ParseError> {
    let mut url = Url::parse("https://example.invalid/catalog?view=compact")?;
    url.query_pairs_mut()
        .append_pair("tag", raw_tag)
        .append_pair("tag", "active");
    Ok(url)
}

fn main() -> Result<(), url::ParseError> {
    let tag = "north + south & #東京 %20";
    let outgoing = build_url(tag)?;
    let reparsed = Url::parse(outgoing.as_str())?;
    let decoded: Vec<_> = reparsed.query_pairs().collect();
    let observed: Vec<_> = decoded
        .iter()
        .map(|(key, value)| (key.as_ref(), value.as_ref()))
        .collect();

    println!("tag_preserved={} values={observed:?}", observed[1].1 == tag);
    assert!(reparsed.fragment().is_none());
    assert_eq!(observed.len(), 3);
    assert_eq!(observed[0], ("view", "compact"));
    assert_eq!(observed[2], ("tag", "active"));
    assert_eq!(observed[1], ("tag", tag));
    Ok(())
}
```

## Reproduce the extra encoding layer

In a scratch copy, encode the tag before passing it to the query serializer.

```diff
-    url.query_pairs_mut()
-        .append_pair("tag", raw_tag)
-        .append_pair("tag", "active");
+    let encoded: String = url::form_urlencoded::byte_serialize(raw_tag.as_bytes()).collect();
+    url.query_pairs_mut()
+        .append_pair("tag", &encoded)
+        .append_pair("tag", "active");
```

Run the commands in the scratch crate.

```powershell
cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
cargo run --locked --offline
```

The pinned dependencies must be in Cargo's cache. Populate it from the configured registry first if needed.

The one-pass parse returned `north+%2B+south+%26+%23%E6%9D%B1%E4%BA%AC+%2520` as the first tag value. Its comparison with the original text failed and the process exited 101.

## Verify a single serialization boundary

Restore the original Rust block and rerun `cargo run --locked --offline`. The value and all query-pair assertions passed.

```text
tag_preserved=true values=[("view", "compact"), ("tag", "north + south & #東京 %20"), ("tag", "active")]
```

The fixture verifies the exact fields and their order, and confirms that no fragment was created. It does not send the URL to a server or verify a particular framework's duplicate-key policy.

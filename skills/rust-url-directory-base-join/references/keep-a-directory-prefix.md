# Keep a directory prefix when joining URLs

Run in a scratch Cargo project. The base contains a percent-encoded component and a version segment. It also carries a query and fragment so the test checks that adding a slash operates on the parsed path. The fixture's item-name format accepts ASCII letters and digits, spaces, hyphens, underscores, and periods within a name.

Save as `Cargo.toml`.

```toml
[package]
name = "url-directory-base-example"
version = "0.1.0"
edition = "2021"

[dependencies]
url = "=2.5.9"
```

Save as `src/main.rs`.

```rust
use std::error::Error;
use url::Url;

const BASE: &str = "https://reports.example.invalid/teams/north%20desk/v1?lang=en#config";
const RELATIVE: &str = "jobs?limit=2";
const EXPECTED: &str = "/teams/north%20desk/v1/jobs";

fn directory_base(mut base: Url) -> Result<Url, &'static str> {
    let needs_slash = !base.path().ends_with('/');
    {
        let mut path = base
            .path_segments_mut()
            .map_err(|()| "directory base requires hierarchical path segments")?;
        if needs_slash {
            path.push("");
        }
    }
    Ok(base)
}

fn append_item_name(mut collection: Url, name: &str) -> Result<Url, &'static str> {
    let valid_characters = name
        .bytes()
        .all(|byte| byte.is_ascii_alphanumeric() || b" -_.".contains(&byte));
    if name.is_empty() || matches!(name, "." | "..") || !valid_characters {
        return Err("expected one supported item-name segment");
    }
    collection
        .path_segments_mut()
        .map_err(|()| "item URL requires path segments")?
        .pop_if_empty()
        .push(name);
    Ok(collection)
}

fn main() -> Result<(), Box<dyn Error>> {
    let raw = Url::parse(BASE)?;
    let wrong = raw.join(RELATIVE)?;
    assert_eq!(wrong.path(), "/teams/north%20desk/jobs");

    let directory = directory_base(raw)?;
    assert_eq!(directory.path(), "/teams/north%20desk/v1/");
    assert_eq!(directory.query(), Some("lang=en"));
    assert_eq!(directory.fragment(), Some("config"));
    assert_eq!(directory_base(directory.clone())?, directory);

    let jobs = directory.join(RELATIVE)?;
    assert_eq!(jobs.path(), EXPECTED);
    assert_eq!(jobs.query(), Some("limit=2"));
    assert_eq!(jobs.fragment(), None);
    assert_eq!(jobs.origin(), directory.origin());
    assert!(jobs.path().starts_with(directory.path()));
    assert_eq!(
        jobs.as_str(),
        "https://reports.example.invalid/teams/north%20desk/v1/jobs?limit=2"
    );

    let status = directory.join("/status")?;
    assert_eq!(status.path(), "/status");
    assert!(!status.path().starts_with(directory.path()));

    let collection = directory.join("jobs/")?;
    let item = append_item_name(collection.clone(), "night shift")?;
    assert_eq!(item.path(), "/teams/north%20desk/v1/jobs/night%20shift");
    for invalid_name in ["", ".", "..", "two/names"] {
        assert!(append_item_name(collection.clone(), invalid_name).is_err());
    }

    assert!(directory_base(Url::parse("mailto:reports@example.invalid")?).is_err());
    println!("Relative resolution retained v1 and encoded the appended item segment");
    Ok(())
}
```

Run `cargo run`. The first join drops `v1`. The normalized base retains `v1` when resolving the application-defined jobs route, and that route uses its own query. The rooted status route resolves outside the directory prefix. The item-name policy encodes the space in `night shift` and rejects values that violate the fixture's segment contract. A URL without hierarchical segments is rejected as a directory base.

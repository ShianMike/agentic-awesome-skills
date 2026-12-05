# Keep a directory prefix when joining URLs

Run in a scratch Cargo project. The base contains a percent-encoded component and a version segment. It also carries a query and fragment so the test checks that adding a slash operates on the parsed path.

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

fn join_within_directory(base: &Url, route: &str) -> Result<Url, Box<dyn Error>> {
    assert!(base.path().ends_with('/'), "normalize the directory first");
    let resolved = base.join(route)?;
    if resolved.origin() != base.origin() || !resolved.path().starts_with(base.path()) {
        return Err("resolved URL is outside the configured directory".into());
    }
    Ok(resolved)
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

    let jobs = join_within_directory(&directory, RELATIVE)?;
    assert_eq!(jobs.path(), EXPECTED);
    assert_eq!(jobs.query(), Some("limit=2"));
    assert_eq!(jobs.fragment(), None);
    assert_eq!(jobs.origin(), directory.origin());
    assert_eq!(
        jobs.as_str(),
        "https://reports.example.invalid/teams/north%20desk/v1/jobs?limit=2"
    );

    let status = directory.join("/status")?;
    assert_eq!(status.path(), "/status");
    assert_eq!(directory.join("../jobs")?.path(), "/teams/north%20desk/jobs");
    assert!(join_within_directory(&directory, "../jobs").is_err());
    assert!(join_within_directory(&directory, "/status").is_err());

    let mut item = directory.join("jobs/")?;
    item.path_segments_mut()
        .map_err(|()| "item URL requires path segments")?
        .pop_if_empty()
        .push("night shift");
    assert_eq!(item.path(), "/teams/north%20desk/v1/jobs/night%20shift");

    assert!(directory_base(Url::parse("mailto:reports@example.invalid")?).is_err());
    println!("Relative resolution retained v1 and encoded the appended item segment");
    Ok(())
}
```

Run `cargo run`. The first join drops `v1`. The normalized base retains `v1` when resolving the relative jobs route, and that route uses its own query. Ordinary joins resolve the rooted path and parent-relative route outside `v1/`. The containment check rejects both. The raw item name becomes one encoded segment, and a URL without hierarchical segments is rejected as a directory base.

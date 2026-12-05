---
name: rust-url-directory-base-join
description: Keep a configured directory prefix when resolving Rust url::Url child paths. Verify trailing slashes, rooted paths, queries, and encoded segments.
category: development
risk: critical
source: self
source_type: self
author: ShianMike
date_added: "2026-12-02"
tags: [rust, url, uri, parsing, testing]
---

# Rust URL directory bases

## When to Use

- A Rust client resolves a relative route with `Url::join` and loses the last component of its configured base path.
- A base configuration permits both slash-terminated and non-terminated forms of a directory prefix.
- A URL builder appends a raw data value that needs to occupy a single path segment.

## Prerequisites

- Identify the parsed base URL, the relative input, and the expected complete output URL.
- Confirm whether the configuration represents a resource, a directory, or an origin.
- Clarify which query and fragment values the resolved URL should carry.

## Workflow

1. **Reproduce the lost prefix.** Use a multi-segment base and join a relative child. Assert the exact path and query. Without a trailing slash, the last component is treated as the resource name and is replaced during a relative join.
2. **Normalize a confirmed directory base.** Parse the configuration as a `Url`, obtain its mutable path segments, and append an empty segment if the path lacks a trailing slash. Return an error for URLs without hierarchical path segments. Normalize once at the configuration boundary when appropriate.
3. **Choose the matching path operation.** Use `join` for routes defined by the application. A leading slash starts at the origin root, and parent components can leave a directory base. When the route must stay under the prefix, check the resolved origin and slash-terminated base path. Map any caller-selected route keys to known routes. For a raw item name, validate it against the route's allowed segment format before calling `path_segments_mut().push()`. Reject empty names, `.`, and `..` when a child segment is required. The URL crate skips dot segments passed to `push`.
4. **Check the whole URL.** Test both accepted directory spellings, a percent-encoded component, the intended query and fragment, and a rooted child if callers use one. For a required prefix, include a relative route with a parent component. Verify idempotence for normalization and keep the route's expected resolution in the regression test.
5. **Exercise the caller's URL builder.** Verify its final path and query before triggering any I/O. Preserve resource-style resolution where the configuration represents an existing resource.

## Example

Run [Keep a directory prefix](references/keep-a-directory-prefix.md). It reproduces the dropped version segment, checks an application-defined route against the directory prefix, and tests an item-name policy that keeps valid names in a single segment.

## Limitations

- The fixture operates on hierarchical HTTPS URLs and synthetic paths. Other schemes and platform-specific file URL construction need their own tests.
- Directory normalization changes relative resolution semantics. Apply it only where the configuration describes a directory.
- URL parsing and percent encoding do not verify that an endpoint exists or is reachable.
- The parsed URL path may differ from the path a downstream router uses after normalization. Enforce any authorization requirement against the router's canonical route or resource identity.

## Safety and Side Effects

- Run the example in a scratch Cargo project. It writes build artifacts and resolves only in-memory values under a reserved example host.
- Inspect the final URL through the client's existing validation if the code later makes requests.
- Avoid logging sensitive query data in regression evidence. Synthetic parameters are enough to demonstrate path resolution.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Systems programming Rust project](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/systems-programming-rust-project/SKILL.md)
- [Url::join](https://docs.rs/url/latest/url/struct.Url.html#method.join)
- [URL path segment editing](https://docs.rs/url/latest/url/struct.PathSegmentsMut.html)

---
name: htmx-history-restore-responses
description: Fix htmx history restores that receive a fragment instead of a page. Verify full and partial GET responses, pushed URLs, and the corresponding Vary headers.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [htmx, html, http, history, server-rendering]
---

# htmx history restore responses

A URL pushed into browser history must work as a direct navigation and after a miss in htmx's history cache. A shared route can serve fragments to ordinary htmx interactions and full documents to navigation and history restoration.

## When to Use

- A pushed URL displays an incomplete page after reload or opening in another tab.
- Back or forward navigation restores a fragment without the surrounding page structure.
- The same GET route renders both a document and a fragment based on htmx request headers.

## Prerequisites

Identify the htmx version, history mode, pushed URL, swap target, and route that emits the HTML. Trace request headers through middleware. Reuse one source of data and shared templates across full and partial render paths where possible.

## 1. Identify each request representation

- Exercise a direct GET, an ordinary htmx GET, and a history restore with an empty history cache. Record `HX-Request` and `HX-History-Restore-Request`, and inspect the actual HTML returned to each.
- Handle the history restore as a page request when `HX-History-Restore-Request` is `true`, including with clients that also send `HX-Request`. Use `HX-Request` to select a fragment for ordinary partial requests.
- Configure `historyRestoreAsHxRequest` according to the installed htmx version. When `HX-Request` selects fragments, set it to `false` so a history restore does not also signal a normal partial request. Verify the emitted headers in the real browser.

## 2. Preserve the route's rendering and cache contract

- Ensure a full response includes the layout and the history element required by the app. Confirm the fragment includes exactly what the chosen swap strategy expects.
- When a cacheable response varies by request headers, include all headers that select representations in `Vary` on both versions. Preserve any existing `Vary` fields. If conditional GETs are supported, compute validators from the selected representation.
- Keep access checks and request identity partitioning in the normal server path. Choose cache controls independently for private or personalized pages.

## 3. Check navigation as well as the request

- Test the server routes using the exact header combinations you support. Assert structural HTML and the cache metadata. Include a direct link to the pushed URL.
- In the application, exercise the boosted or fragment navigation, then clear or miss the history cache and test back and forward. Verify the restored history element, title, and any required widget initialization.
- Check behavior with the deployed cache and server configuration when a shared cache is involved.

## Example

Run [check the response for a history cache miss](references/serve-the-full-history-page.md) to test the server's response contract with four local synthetic GET requests.

## Limitations

- The fixture verifies HTTP responses on a loopback server. It does not run htmx in a browser, exercise actual storage, or test a deployed proxy or cache.
- Other swap modes, redirects, `hx-history-elt`, and history-disabled views can require additional checks.

## Safety and Side Effects

Use a local test server with synthetic content. The example listens on an ephemeral loopback port and closes its own server. Render untrusted values through the application's escaping rules.

## Related Skills and Documentation

- [htmx history support](https://htmx.org/docs/#history)
- [htmx caching guidance](https://htmx.org/docs/#caching)
- [HTTP Vary field](https://www.rfc-editor.org/rfc/rfc9110.html#name-vary)
- [Django Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/django-pro/SKILL.md)

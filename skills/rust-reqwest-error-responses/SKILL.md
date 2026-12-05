---
name: rust-reqwest-error-responses
description: Fix Rust Reqwest clients that decode HTTP failures as success. Check status before JSON parsing and preserve bounded error details without consuming the response prematurely.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, reqwest, http, json, error-handling]
---

# Rust Reqwest Error Responses

## When to Use

- A Reqwest call returns a response and JSON decoding succeeds even though the server returned an error status.
- Error handling loses a status, request ID, or response body needed to diagnose a failure.
- The endpoint's success criteria exclude redirects or require a distinct body format for some statuses.

## Prerequisites

- The Reqwest client call and the expected status and body contract for the endpoint.
- A synthetic success response and an error response with compatible body shapes.
- The application's response size, timeout, and error data retention policies.

## 1. Classify the response before decoding

- Separate transport failure from an HTTP response. A successful `send().await` can return a response carrying an error status.
- Inspect `Response::status()` against the endpoint contract. If only 2xx results are accepted, check `is_success()` before decoding.
- Use `error_for_status_ref()` when you need Reqwest's status error and still need to read the same response. It checks client and server error statuses.
- Choose the success decoder by status and content type. Endpoints can return an empty successful response or multiple representation formats.

## 2. Preserve a bounded error detail

- Capture status and permitted response metadata before consuming the body. Keep status available even if reading or decoding the error detail fails.
- Read error data with a byte budget. `Response::chunk()` lets the caller stop retaining data once the preview is full. Keep the request timeout active while reading.
- Mark truncation and follow existing redaction rules before storing or logging any detail. Treat a remote response body as untrusted data.
- Pass the classified outcome to the existing retry logic with the method, status, and allowed response metadata. Keep retry eligibility consistent with the endpoint contract.

## 3. Prove the response-routing behavior

- Use a non-success response with JSON that the success type would accept. Assert it produces an HTTP failure with the correct status.
- Verify an accepted response still uses the normal decoder and malformed success JSON yields a decode error.
- Assert an oversized failure body yields only the permitted prefix. A failed detail read should preserve the known status.
- Test unexpected redirects and empty responses when they matter to the client, and test actual transport behavior separately.

## Example

Run [Classify before decoding](references/classify-before-decoding.md). It uses real Reqwest response values built from in-memory HTTP responses and verifies status-aware decoding and error-body bounds.

## Limitations

- The fixture constructs responses in memory and tests classification after receipt. Connection errors, decompression, timeouts, and redirect policy require integration tests.
- The byte budget bounds the stored preview. The HTTP client and response stream have their own resource and timeout behavior.

## Safety and Side Effects

- The example uses synthetic bodies in a scratch Cargo project and writes local build artifacts.
- Keep real response bodies out of diagnostics unless the application's size and redaction rules permit them.

## Related Skills and Documentation

- [Rust async patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-async-patterns/SKILL.md)
- [API design principles](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/api-design-principles/SKILL.md)
- [Reqwest Response](https://docs.rs/reqwest/latest/reqwest/struct.Response.html)
- [Reqwest Response::error_for_status_ref](https://docs.rs/reqwest/latest/reqwest/struct.Response.html#method.error_for_status_ref)
- [Reqwest Response::chunk](https://docs.rs/reqwest/latest/reqwest/struct.Response.html#method.chunk)

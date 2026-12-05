---
name: http-download-filename-encoding
description: "Preserve download filenames across browser locales with Content-Disposition filename and filename*. Use when downloaded reports lose Unicode or have the wrong name."
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [http, downloads, internationalization, testing]
---

# HTTP Download Filename Encoding

## Overview

Verify the filename a browser suggests for an HTTP download. A response can contain the correct CSV or PDF bytes while giving users a generic or mangled filename. Compare the final response headers and the browser download event with the product's naming contract.

## When to Use

- Downloaded exports lose accents or non-Latin characters in their names.
- The intended name is set in the application but a redirect, storage service, or proxy supplies a different one.
- A test checks only the response body and misses a filename regression.

## Prerequisites

Identify the final response that delivers the bytes, the intended Unicode filename and extension, and a safe ASCII fallback. Know whether the product uses a normal browser link, an HTML download attribute, or a client-generated blob. The fixture needs Python, Playwright, and installed Chrome.

## How It Works

### 1. Trace which response controls the name

Capture the final response after redirects and compare its `Content-Disposition`, media type, and browser-suggested name. If a proxy or signed storage URL supplies the last response, inspect the header the browser actually receives. Check markup or JavaScript when the browser downloads a blob rather than navigating to the HTTP endpoint.

### 2. Generate a single attachment header

Use a maintained header formatter where available. Supply an ASCII `filename` and an extended `filename*` for the UTF-8 name when both forms are needed. Keep the plain fallback first. Use the RFC 8187 percent-encoded UTF-8 bytes for the extended parameter, with an empty language tag if unused. Spaces in this parameter are encoded as `%20`. Keep duplicate disposition parameters out of the final header.

Treat names as display metadata. Validate the basename in the naming layer, preserve an extension appropriate for the actual media type, and keep path components and control characters out of the header. Returning a name from the header does not assign a destination path on the user's machine.

### 3. Check the product's download entry point

Use a normal browser download fixture so the test can observe the suggested filename. Check the header and the saved bytes separately. Try a non-ASCII filename and the ordinary ASCII case. Exercise any real redirect or generated-blob path the product uses. Report the browsers and client modes you actually tested.

## Examples

A report body downloads successfully, but the browser suggests `report.csv` instead of `résumé.csv`. Use the [loopback download fixture](references/verify-browser-download-name.md) to compare the fallback-only header with a UTF-8 extended parameter.

## Limitations

- Browser-reported suggestions are separate from the filename a platform saves after user edits, OS normalization, extension policies, or duplicate file handling.
- The fixture checks an HTTP link in Chrome. Cross-origin download attributes, cloud storage redirects, and JavaScript-generated downloads each need their own test.
- Standards define the header grammar. A receiver's handling of legacy fallback and malformed headers varies.

## Safety and side effects

The worked test serves a synthetic CSV on loopback and the browser saves the download in its temporary profile. It closes both the server and browser when it finishes. It needs no credentials, customer data, or external connection.

## Sources and related skills

- [RFC 6266 section 4.3](https://www.rfc-editor.org/rfc/rfc6266.html#section-4.3) defines the filename parameters.
- [RFC 8187 section 3.2](https://www.rfc-editor.org/rfc/rfc8187.html#section-3.2) defines the extended parameter encoding.
- [HTTP response header and status design](https://github.com/sickn33/agentic-awesome-skills/blob/298b56af1b9af6a1bfb274ee0c7e92d8c95e1eb9/skills/api-design-principles/SKILL.md) provides broader API contract guidance.

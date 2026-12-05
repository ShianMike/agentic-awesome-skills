# Classify before decoding

An in-memory HTTP 429 response carries the same JSON as an HTTP 200 response. Reqwest accepts both body shapes as `Reply`. The corrected path checks the status before selecting a decoder and retains an error preview of at most 24 bytes.

Create a scratch directory with a `src` subdirectory. Save the two blocks as `Cargo.toml` and `src/main.rs`.

```toml
[package]
name = "reqwest-error-responses-example"
version = "0.1.0"
edition = "2021"

[dependencies]
http = "=1.5.0"
reqwest = { version = "=0.13.5", default-features = false, features = ["json"] }
serde = { version = "=1.0.229", features = ["derive"] }
tokio = { version = "=1.54.1", features = ["rt"] }
```

```rust
use http::StatusCode;
use reqwest::Response;
use serde::Deserialize;
use tokio::runtime::Builder;

#[derive(Debug, PartialEq, Eq, Deserialize)]
struct Reply {
    id: u32,
}

const SHARED_SHAPE: &str = r#"{"id":42}"#;

fn fixture(status: StatusCode, body: &'static str) -> Response {
    http::Response::builder()
        .status(status)
        .header(http::header::CONTENT_TYPE, "application/json")
        .body(body)
        .unwrap()
        .into()
}

const ERROR_LIMIT: usize = 24;

#[derive(Debug, PartialEq, Eq)]
struct Preview {
    bytes: Vec<u8>,
    truncated: bool,
}

#[derive(Debug)]
enum Outcome {
    Success(Reply),
    Http {
        status: StatusCode,
        detail: reqwest::Result<Preview>,
    },
}

async fn preview(response: &mut Response) -> reqwest::Result<Preview> {
    let mut bytes = Vec::new();
    while let Some(chunk) = response.chunk().await? {
        let remaining = ERROR_LIMIT - bytes.len();
        if chunk.len() > remaining {
            bytes.extend_from_slice(&chunk[..remaining]);
            return Ok(Preview {
                bytes,
                truncated: true,
            });
        }
        bytes.extend_from_slice(&chunk);
    }
    Ok(Preview {
        bytes,
        truncated: false,
    })
}

async fn classify(mut response: Response) -> reqwest::Result<Outcome> {
    let status = response.status();
    if status.is_success() {
        return response.json().await.map(Outcome::Success);
    }

    let detail = preview(&mut response).await;
    Ok(Outcome::Http { status, detail })
}

fn assert_http(outcome: Outcome, expected: StatusCode, body: &[u8], truncated: bool) {
    let Outcome::Http { status, detail } = outcome else {
        panic!("expected an HTTP failure");
    };
    assert_eq!(status, expected);
    let captured = detail.unwrap();
    assert_eq!(captured.bytes, body);
    assert_eq!(captured.truncated, truncated);
}

async fn verify() -> reqwest::Result<()> {
    let parsed = fixture(StatusCode::TOO_MANY_REQUESTS, SHARED_SHAPE)
        .json::<Reply>()
        .await?;
    assert_eq!(parsed, Reply { id: 42 });

    let failed = fixture(StatusCode::TOO_MANY_REQUESTS, SHARED_SHAPE);
    let err = failed.error_for_status_ref().unwrap_err();
    assert_eq!(err.status(), Some(StatusCode::TOO_MANY_REQUESTS));
    assert_http(
        classify(failed).await?,
        StatusCode::TOO_MANY_REQUESTS,
        SHARED_SHAPE.as_bytes(),
        false,
    );

    let Outcome::Success(reply) = classify(fixture(StatusCode::OK, SHARED_SHAPE)).await? else {
        panic!("expected a decoded success");
    };
    assert_eq!(reply, Reply { id: 42 });

    let large = fixture(
        StatusCode::SERVICE_UNAVAILABLE,
        "abcdefghijklmnopqrstuvwxyz",
    );
    assert_http(
        classify(large).await?,
        StatusCode::SERVICE_UNAVAILABLE,
        b"abcdefghijklmnopqrstuvwx",
        true,
    );
    assert_http(
        classify(fixture(StatusCode::FOUND, "")).await?,
        StatusCode::FOUND,
        b"",
        false,
    );

    let malformed = classify(fixture(StatusCode::OK, "invalid JSON"))
        .await
        .unwrap_err();
    assert!(malformed.is_decode());
    Ok(())
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    Builder::new_current_thread().build()?.block_on(verify())?;
    println!("verified 429 classification, 24-byte error preview, redirect, and success decoding");
    Ok(())
}
```

Run the following from the scratch directory. Omit `--offline` if the pinned dependencies need to be fetched.

```text
cargo generate-lockfile --offline
cargo run --locked --offline
```

A successful run checks the body-only misclassification, the status and full short 429 detail, the truncated 503 preview, and an unexpected 302. It also checks valid and malformed success JSON. The fixture constructs Reqwest responses directly and needs no listening network service.

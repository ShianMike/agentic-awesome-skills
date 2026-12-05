# Return only the inserted ID

The fixture inserts two jobs, then retries the first key with different payload text. The row most recently inserted belongs to the second job. Tested on Windows with Rust 1.99.1, SQLx 0.9.1, Tokio 1.54.1, and SQLite 3.54.1.

## Create a scratch crate

Save this manifest as `Cargo.toml`.

```toml
[package]
name = "sqlx-conflict-rowid-example"
version = "0.1.0"
edition = "2021"

[dependencies]
sqlx = { version = "=0.9.1", default-features = false, features = ["runtime-tokio", "sqlite"] }
tokio = { version = "=1.54.1", features = ["rt"] }
```

Save this program as `src/main.rs`.

```rust
use sqlx::{Connection, SqliteConnection};

const INSERT: &str =
    "INSERT INTO jobs (slug, payload) VALUES (?1, ?2) ON CONFLICT(slug) DO NOTHING";

async fn insert_if_absent(
    db: &mut SqliteConnection,
    slug: &str,
    payload: &str,
) -> sqlx::Result<Option<i64>> {
    sqlx::query_scalar::<sqlx::Sqlite, i64>(
        "INSERT INTO jobs (slug, payload) VALUES (?1, ?2) \
         ON CONFLICT(slug) DO NOTHING RETURNING id",
    )
    .bind(slug)
    .bind(payload)
    .fetch_optional(db)
    .await
}

async fn verify() -> sqlx::Result<()> {
    let mut db = SqliteConnection::connect("sqlite::memory:").await?;
    let sqlite: String = sqlx::query_scalar("SELECT sqlite_version()")
        .fetch_one(&mut db)
        .await?;
    println!("SQLite {sqlite}");

    sqlx::query(
        "CREATE TABLE jobs (id INTEGER PRIMARY KEY, slug TEXT UNIQUE, payload TEXT NOT NULL)",
    )
    .execute(&mut db)
    .await?;

    let first = insert_if_absent(&mut db, "compile", "original").await?;
    let second = insert_if_absent(&mut db, "package", "pending").await?;
    assert_eq!((first, second), (Some(1), Some(2)));

    let diagnostic = sqlx::query(INSERT)
        .bind("compile")
        .bind("ignored")
        .execute(&mut db)
        .await?;
    println!(
        "conflict affected={} connection_rowid={}",
        diagnostic.rows_affected(),
        diagnostic.last_insert_rowid()
    );
    assert_eq!(
        (diagnostic.rows_affected(), diagnostic.last_insert_rowid()),
        (0, 2)
    );

    let duplicate = insert_if_absent(&mut db, "compile", "ignored").await?;
    let fresh = insert_if_absent(&mut db, "document", "new").await?;
    let rows: Vec<(i64, String, String)> =
        sqlx::query_as("SELECT id, slug, payload FROM jobs ORDER BY id")
            .fetch_all(&mut db)
            .await?;
    println!("duplicate={duplicate:?} fresh={fresh:?} rows={rows:?}");

    assert_eq!(duplicate, None);
    assert_eq!(fresh, Some(3));
    assert_eq!(
        rows,
        vec![
            (1, "compile".into(), "original".into()),
            (2, "package".into(), "pending".into()),
            (3, "document".into(), "new".into()),
        ]
    );
    Ok(())
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let runtime = tokio::runtime::Builder::new_current_thread()
        .enable_all()
        .build()?;
    runtime.block_on(verify())?;
    Ok(())
}
```

## Reproduce the stale ID

In a scratch copy, replace the body of `insert_if_absent` with the connection's last insert ID path.

```diff
-    sqlx::query_scalar::<sqlx::Sqlite, i64>(
-        "INSERT INTO jobs (slug, payload) VALUES (?1, ?2) \
-         ON CONFLICT(slug) DO NOTHING RETURNING id",
-    )
-    .bind(slug)
-    .bind(payload)
-    .fetch_optional(db)
-    .await
+    let result = sqlx::query(INSERT)
+        .bind(slug)
+        .bind(payload)
+        .execute(db)
+        .await?;
+    Ok(Some(result.last_insert_rowid()))
```

Run the commands from the crate directory.

```powershell
cargo generate-lockfile --offline
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
cargo run --locked --offline
```

The pinned dependencies must be in Cargo's local cache. Populate it from the configured registry first if needed.

The diagnostic insert affected zero rows and reported connection row ID 2. The variant returned `Some(2)` for the duplicate even though that ID belonged to `package`. The duplicate assertion failed and the process exited 101.

## Verify the statement result

Restore the complete Rust block and rerun `cargo run --locked --offline`. The duplicate returned `None`. The new job returned `Some(3)`. The row assertions also confirmed that ID 1 kept its original payload and ID 2 still belonged to `package`.

The fixture exercises a single in-memory SQLite connection without a surrounding transaction. It does not test concurrent writers, multiple rows per statement, trigger effects, or commit failure.

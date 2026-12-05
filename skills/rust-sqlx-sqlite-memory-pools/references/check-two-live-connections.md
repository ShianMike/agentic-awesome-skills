# Check two live SQLx SQLite connections

Run in a scratch Cargo project. The first test holds its original connection while leasing another from the same pool. With a connection-private filename, the two leases see different databases. The second test parses one shared in-memory configuration and checks the same sequence.

Save as `Cargo.toml`.

```toml
[package]
name = "sqlx-memory-pool-example"
version = "0.1.0"
edition = "2021"

[dependencies]
sqlx = { version = "=0.9.1", default-features = false, features = ["runtime-tokio", "sqlite"] }
tokio = { version = "=1.54.1", features = ["rt"] }
```

Save as `src/main.rs`.

```rust
use sqlx::{
    sqlite::{SqliteConnectOptions, SqlitePoolOptions},
    SqliteConnection, SqlitePool,
};
use std::time::Duration;
use tokio::runtime::Builder;

async fn open_pool(options: SqliteConnectOptions) -> Result<SqlitePool, sqlx::Error> {
    SqlitePoolOptions::new()
        .max_connections(2)
        .idle_timeout(None)
        .max_lifetime(None)
        .acquire_timeout(Duration::from_secs(5))
        .connect_with(options)
        .await
}

async fn seed(connection: &mut SqliteConnection) -> Result<(), sqlx::Error> {
    sqlx::query("CREATE TABLE jobs (id INTEGER PRIMARY KEY, label TEXT NOT NULL)")
        .execute(&mut *connection)
        .await?;
    sqlx::query("INSERT INTO jobs (id, label) VALUES (?, ?)")
        .bind(7_i64)
        .bind("ready")
        .execute(&mut *connection)
        .await?;
    Ok(())
}

async fn table_exists(connection: &mut SqliteConnection) -> Result<bool, sqlx::Error> {
    let count: i64 = sqlx::query_scalar(
        "SELECT COUNT(*) FROM sqlite_schema WHERE type = 'table' AND name = 'jobs'",
    )
    .fetch_one(&mut *connection)
    .await?;
    Ok(count == 1)
}

async fn check_private() -> Result<(), sqlx::Error> {
    let pool = open_pool(SqliteConnectOptions::new().filename(":memory:")).await?;
    let mut writer = pool.acquire().await?;
    seed(&mut writer).await?;
    assert!(table_exists(&mut writer).await?);

    let mut reader = pool.acquire().await?;
    assert!(!table_exists(&mut reader).await?);
    drop(reader);
    drop(writer);
    pool.close().await;
    Ok(())
}

async fn check_shared() -> Result<(), sqlx::Error> {
    let options: SqliteConnectOptions = "sqlite::memory:".parse()?;
    let pool = open_pool(options.clone()).await?;
    let mut writer = pool.acquire().await?;
    seed(&mut writer).await?;
    let mut reader = pool.acquire().await?;
    assert!(table_exists(&mut reader).await?);
    let row: (i64, String) = sqlx::query_as("SELECT id, label FROM jobs")
        .fetch_one(&mut *reader)
        .await?;
    assert_eq!(row, (7, String::from("ready")));

    let independent = open_pool("sqlite::memory:".parse()?).await?;
    let mut isolated = independent.acquire().await?;
    assert!(!table_exists(&mut isolated).await?);
    drop(isolated);
    independent.close().await;

    drop(reader);
    drop(writer);
    pool.close().await;

    let reopened = open_pool(options).await?;
    let mut fresh = reopened.acquire().await?;
    assert!(!table_exists(&mut fresh).await?);
    drop(fresh);
    reopened.close().await;
    Ok(())
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    Builder::new_current_thread()
        .enable_all()
        .build()?
        .block_on(async {
            check_private().await?;
            check_shared().await?;
            Ok::<(), sqlx::Error>(())
        })?;
    println!("Private leases isolated the schema and shared leases saw the data until pool close");
    Ok(())
}
```

Run `cargo run`. In the private case only the writer sees the table. The shared pool's other connection sees `(7, "ready")`, while a separately parsed memory pool has an empty schema. Once every lease returns and the shared pool closes, reconnecting with its original options returns an empty database.

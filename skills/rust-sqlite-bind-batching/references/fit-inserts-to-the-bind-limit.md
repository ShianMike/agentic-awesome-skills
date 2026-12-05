# Fit inserts to the active SQLite limit

Use a scratch Cargo project. The example lowers the in-memory connection's variable limit to five. Each statement shares one parameter for the batch and binds two parameters per row. Two rows fit exactly. An insert of three rows in one statement requires seven slots.

Save as `Cargo.toml`.

```toml
[package]
name = "sqlite-bind-batching-example"
version = "0.1.0"
edition = "2021"

[dependencies]
rusqlite = { version = "=0.41.1", features = ["bundled", "limits"] }
```

Save as `src/main.rs`.

```rust
use rusqlite::{limits::Limit, params_from_iter, Connection, Error as SqlError, ErrorCode};
use std::error::Error;

const VARIABLE_LIMIT: Limit = Limit::SQLITE_LIMIT_VARIABLE_NUMBER;

fn test_connection() -> rusqlite::Result<Connection> {
    let connection = Connection::open_in_memory()?;
    connection.execute_batch(
        "CREATE TABLE metrics (
            batch INTEGER NOT NULL,
            item INTEGER NOT NULL,
            value INTEGER NOT NULL,
            PRIMARY KEY (batch, item)
        );",
    )?;
    connection.set_limit(VARIABLE_LIMIT, 5)?;
    assert_eq!(connection.limit(VARIABLE_LIMIT)?, 5);
    Ok(connection)
}

fn insert_rows(
    connection: &Connection,
    batch: i64,
    rows: &[(i64, i64)],
) -> rusqlite::Result<usize> {
    let tuples = vec!["(?1, ?, ?)"; rows.len()].join(", ");
    let sql = format!("INSERT INTO metrics (batch, item, value) VALUES {tuples}");
    let bindings =
        std::iter::once(batch).chain(rows.iter().flat_map(|&(item, value)| [item, value]));
    connection.execute(&sql, params_from_iter(bindings))
}

fn insert_atomically(
    connection: &mut Connection,
    batch: i64,
    rows: &[(i64, i64)],
) -> Result<usize, Box<dyn Error>> {
    if rows.is_empty() {
        return Ok(0);
    }
    let limit = usize::try_from(connection.limit(VARIABLE_LIMIT)?)?;
    let rows_per_chunk = limit.saturating_sub(1) / 2;
    if rows_per_chunk == 0 {
        return Err("SQLite parameter budget cannot fit one row".into());
    }

    let transaction = connection.transaction()?;
    let mut inserted = 0;
    for chunk in rows.chunks(rows_per_chunk) {
        inserted += insert_rows(&transaction, batch, chunk)?;
    }
    transaction.commit()?;
    Ok(inserted)
}

fn stored_rows(connection: &Connection, batch: i64) -> rusqlite::Result<Vec<(i64, i64)>> {
    let mut statement =
        connection.prepare("SELECT item, value FROM metrics WHERE batch = ? ORDER BY item")?;
    let rows = statement.query_map([batch], |row| Ok((row.get(0)?, row.get(1)?)))?;
    rows.collect()
}

fn main() -> Result<(), Box<dyn Error>> {
    let mut connection = test_connection()?;
    let rows = [(11, 10), (12, 20), (13, 30)];
    let error = insert_rows(&connection, 1, &rows).unwrap_err();
    assert!(matches!(
        error,
        SqlError::SqlInputError { msg, .. } if msg == "too many SQL variables"
    ));
    assert!(stored_rows(&connection, 1)?.is_empty());

    assert_eq!(insert_atomically(&mut connection, 1, &rows)?, 3);
    assert_eq!(stored_rows(&connection, 1)?, rows);
    assert_eq!(insert_atomically(&mut connection, 1, &[])?, 0);

    let duplicate = [(21, 100), (22, 200), (21, 300)];
    let error = insert_atomically(&mut connection, 2, &duplicate).unwrap_err();
    let sqlite_error = error.downcast_ref::<SqlError>().unwrap();
    assert_eq!(
        sqlite_error.sqlite_error_code(),
        Some(ErrorCode::ConstraintViolation)
    );
    assert!(stored_rows(&connection, 2)?.is_empty());
    assert_eq!(stored_rows(&connection, 1)?, rows);

    connection.set_limit(VARIABLE_LIMIT, 2)?;
    let error = insert_atomically(&mut connection, 3, &rows[..1]).unwrap_err();
    assert_eq!(
        error.to_string(),
        "SQLite parameter budget cannot fit one row"
    );
    assert!(stored_rows(&connection, 3)?.is_empty());

    println!(
        "SQLite {}: three rows committed in chunks and the duplicate batch rolled back",
        rusqlite::version()
    );
    Ok(())
}
```

Run `cargo run`. The fixture checks the oversized insert error and verifies that it wrote zero rows. It then commits all three rows in chunks of two and one. A second batch repeats a key in its final chunk, causing a constraint violation. The fixture checks that none of the second batch survives and the first batch retains its stored values. Finally, a two-slot budget rejects even one row before attempting an insert.

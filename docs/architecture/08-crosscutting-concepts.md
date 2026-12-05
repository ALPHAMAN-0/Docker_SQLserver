# 8. Crosscutting concepts

## Authentication and access

- Only the SQL Server `sa` login is set up. No other logins or users are created by the repo.
- The watcher uses `sa` to reach the server (`-U sa`).
- The port is open to the local network, so anyone who can reach it can try the login (see [11](11-risks-and-technical-debt.md)).

## Configuration

- Compose reads secrets and options from the environment. The compose file has no secret values.
- Database names are fixed in the compose file (`DB_NAME`) and in `scripts/02_storeDb.sql` (`storeDb`).

## Persistence

- Data lives in the named volume `mssql-data`.
- Each rebuild drops and recreates the database. Nothing in the repo keeps data across a save.
- The rebuild marker is a `scripts_fingerprint` extended property stored in the database. A restart with unchanged scripts skips the rebuild.

## Error handling

- `sql-watch.sh` runs with `set -u`. Each step returns 1 on failure with `|| return 1`.
- `sqlcmd` runs with `-b`, so an SQL error gives a non-zero exit.
- A failed run prints `=== FAILED: fix the error above and save again`. The output is written to scripts-run.log.
- If no .sql file exists in `scripts/`, the run stops with a message.

## Logging

- Every run writes its full output to scripts-run.log through `tee`. This includes the `SELECT` results.
- Timestamps use the `TZ` setting, default `UTC`.
- The server's own logs are not collected by the repo.

## Validation

- SQL files are not checked by the repo. SQL Server rejects bad SQL during the run.
- The `Products` table has `CHECK` constraints for `Price` and `Stock` (see `scripts/02_storeDb.sql`).

## Internationalisation

Not applicable: the repo has no user interface and no translated text.

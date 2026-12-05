# 8. Crosscutting concepts

This section covers the concepts that run through the whole repository: access, configuration, persistence, errors, logging and validation.

## Authentication and access

- Only the SQL Server `sa` login is used. The repository creates no other logins or users.
- The watcher connects as `sa` (`-U sa` in `sql-watch.sh`).
- The port is open to the local network, so anyone who can reach it can try the login (see [R2](11-risks-and-technical-debt.md)).

## Configuration

- Compose reads the password from the environment. The Compose file has no secret values.
- Database names are fixed: `DB_NAME` in `docker-compose.yml` for `section_b`, and `storeDb` in `scripts/02_storeDb.sql`.
- Other settings come from the Compose file. The only optional local setting is `TZ`.

## Persistence

- Data lives in the named volume `mssql-data`.
- Each rebuild drops and recreates the database. Nothing in the repository keeps data across a save.
- The rebuild marker is a `scripts_fingerprint` extended property stored in `section_b`. A restart with unchanged scripts skips the rebuild.
- `ALTER DATABASE SCOPED CONFIGURATION SET IDENTITY_CACHE = OFF` keeps identity values from jumping by about 1000 after a server restart (`sql-watch.sh`, `scripts/02_storeDb.sql`).

## Error handling

- `sql-watch.sh` runs with `set -u`. Each step returns 1 on failure with `|| return 1`.
- `sqlcmd` runs with `-b`, so an SQL error gives a non-zero exit.
- A failed run prints `=== FAILED: fix the error above and save again`. The output goes to `scripts-run.log`.
- If no `.sql` file exists in `scripts/`, the run stops with a message.

## Logging

- Every run writes its full output to `scripts-run.log` through `tee`. This includes the `SELECT` results.
- Timestamps use the `TZ` setting, default `UTC`.
- The server's own logs are not collected by the repository.

## Validation

- SQL files are not checked by the repository. SQL Server rejects bad SQL during the run.
- The `Products` table has `CHECK` constraints for `Price` and `Stock` (`scripts/02_storeDb.sql`).

## Internationalisation

Not applicable: the repository has no user interface and no translated text.

**Evidence:** `docker-compose.yml`, `sql-watch.sh`, `scripts/01_section_b.sql`, `scripts/02_storeDb.sql`, `.env.example`

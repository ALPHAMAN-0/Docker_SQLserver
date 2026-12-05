# 6. Runtime view

This section walks through the three scenarios that matter most: the first start, saving a script, and an application connecting. Participant names match the C4 pages.

## First start

The watcher waits for the server to pass its health check. It then rebuilds only if the stored fingerprint differs from the scripts.

```mermaid
sequenceDiagram
  participant D as Developer
  participant C as Compose
  participant S as SQL Server
  participant W as Script Watcher
  D->>C: docker compose up -d
  C->>S: start with the SA password from the environment
  loop health check every 10 s
    C->>S: sqlcmd SELECT 1
  end
  C->>W: start once the server is healthy
  W->>S: wait until SELECT 1 succeeds
  W->>S: read stored fingerprint from section_b
  alt fingerprint differs
    W->>S: drop and recreate section_b, run scripts
    W->>S: store new fingerprint
  else fingerprint matches
    W->>W: log that section_b already matches scripts
  end
```

Sources: `docker-compose.yml` (health check, `depends_on`), `sql-watch.sh` (`until` loop, `applied_fingerprint`).

## Saving a script file

```mermaid
sequenceDiagram
  participant E as Editor
  participant F as Scripts Folder
  participant W as Script Watcher
  participant S as SQL Server
  E->>F: save a .sql file
  loop every 1 s
    W->>F: compute fingerprint
  end
  W->>W: sleep 1 s so the editor finishes writing
  W->>S: drop section_b with ROLLBACK IMMEDIATE and create it
  W->>S: run 01_section_b.sql, then 02_storeDb.sql
  W->>S: store new fingerprint
  W->>W: write OK or FAILED to Run Log
```

If a `sqlcmd` step fails (`-b` is set), the run stops. The log shows `=== FAILED`, and no new fingerprint is stored. The next save or the next start rebuilds again. The README gives the same instruction: fix the line the log points to and save again.

Sources: `sql-watch.sh` (`fingerprint`, `run_scripts`, `rebuild`, main loop), `README.md` ("Save the SQL file").

## An app connects

```mermaid
sequenceDiagram
  participant A as .NET Applications
  participant S as SQL Server
  A->>S: open connection on port 1433 with the DefaultConnection string
  S-->>A: connected to section_b
  A->>S: EF Core query on section_b tables
  S-->>A: rows
```

The connection string format is in `README.md`. The application code is not in this repository.
Note that a rebuild erases the rows an application has written (see [R1](11-risks-and-technical-debt.md)).

**Evidence:** `docker-compose.yml`, `sql-watch.sh`, `README.md`

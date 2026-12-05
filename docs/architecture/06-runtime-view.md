# 6. Runtime view

## Scenario 1: first start with `docker compose up -d`

The watcher waits for the server to pass its health check. It then rebuilds only if the stored fingerprint differs from the scripts.

```mermaid
sequenceDiagram
  participant D as Developer
  participant C as Compose
  participant S as sqlserver container
  participant W as sqlserver-watch container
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

## Scenario 2: saving a script file

```mermaid
sequenceDiagram
  participant E as Editor
  participant F as scripts folder
  participant W as sqlserver-watch container
  participant S as sqlserver container
  E->>F: save a .sql file
  loop every 1 s
    W->>F: compute fingerprint
  end
  W->>W: sleep 1 s so the editor finishes writing
  W->>S: drop section_b with ROLLBACK IMMEDIATE and create it
  W->>S: run 01_section_b.sql, then 02_storeDb.sql
  W->>S: store new fingerprint
  W->>W: write OK or FAILED to scripts-run.log
```

If a `sqlcmd` step fails (`-b` is set), the run stops. The log shows `=== FAILED`, and no new fingerprint is stored. The next start then rebuilds again.

## Scenario 3: a .NET app connects

```mermaid
sequenceDiagram
  participant A as .NET app
  participant S as sqlserver container
  A->>S: open connection on port 1433 with the DefaultConnection string
  S-->>A: connected to section_b
  A->>S: EF Core query on section_b tables
  S-->>A: rows
```

The connection string format is in the README. The app code is not in this repo.

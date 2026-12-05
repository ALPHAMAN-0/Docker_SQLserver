# 5. Building block view

## Level 1

```mermaid
flowchart TB
  subgraph compose["docker-compose.yml"]
    sqlserver["sqlserver service"]
    watch["sqlserver-watch service"]
  end
  volume[("mssql-data volume")]
  script["sql-watch.sh"]
  s1["scripts/01_section_b.sql"]
  s2["scripts/02_storeDb.sql"]
  sqlserver --- volume
  watch --> script
  script -->|"reads and runs"| s1
  script -->|"reads and runs"| s2
  script -->|"sqlcmd"| sqlserver
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| sqlserver service | Runs SQL Server 2022 on port 1433 and keeps its data in the volume | `docker-compose.yml` |
| sqlserver-watch service | Runs the watcher loop, waits for the server to be healthy | `docker-compose.yml` |
| Watcher script | Fingerprints `scripts/`, rebuilds the database, writes the log | `sql-watch.sh` |
| Section B script | Sets up the `section_b` database (empty for now) | `scripts/01_section_b.sql` |
| Store script | Rebuilds `storeDb` with a `Products` table and sample rows | `scripts/02_storeDb.sql` |
| Environment template | Lists the variable names the compose file needs | `.env.example` |
| Ignore rules | Keeps the local env file and run log out of git | `.gitignore` |

## Level 2: watcher script

The watcher script has four functions, run from a main loop.

```mermaid
flowchart TB
  main["main loop in sql-watch.sh"] --> fp["fingerprint of scripts folder"]
  main --> afp["applied fingerprint from section_b"]
  main --> rb["rebuild with log"]
  rb --> rs["run_scripts"]
  rs --> drop["drop and create section_b"]
  rs --> ids["turn off identity cache"]
  rs --> run["run each scripts file with sqlcmd"]
  rs --> store["store new fingerprint in section_b"]
```

Level 2 for the compose file is not applicable: it has two services and no further parts.

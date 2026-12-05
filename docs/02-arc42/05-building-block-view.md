# 5. Building block view

This section shows the parts of the repository and how they fit together. The diagrams live in C4; this section names the source files.

## Level 1: whitebox of the whole system

The system has two containers, a volume, the scripts folder and the run log. The C4 view is in
[C4 Level 2: Container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| SQL Server (service `sqlserver`) | Runs SQL Server 2022 on port 1433 and keeps its data in the volume | `docker-compose.yml` |
| Script Watcher (service `sqlserver-watch`) | Runs the watcher loop after the server passes its health check | `docker-compose.yml` |
| Watcher script | Fingerprints `scripts/`, rebuilds the databases, writes the log | `sql-watch.sh` |
| Section B script | Defines the `section_b` database; it creates no tables yet | `scripts/01_section_b.sql` |
| Store script | Rebuilds `storeDb` with a `Products` table and 5 sample rows | `scripts/02_storeDb.sql` |
| Environment template | Shows the variable names and a placeholder password | `.env.example` |
| Ignore rules | Keep the local env file and the run log out of git | `.gitignore` |
| Line-ending rule | Keeps `*.sh` files LF so bash runs in the container | `.gitattributes` |

## Level 2: Script Watcher

The watcher script has four functions, called from its main loop. The C4 view is in
[C4 Level 3: Component](../03-c4-model/03-component.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Watch Loop | Waits for `SELECT 1` to succeed, then compares fingerprints every second | `sql-watch.sh` (main loop) |
| Fingerprint (`fingerprint`, `applied_fingerprint`) | Hashes the scripts, reads the stored fingerprint from `section_b` | `sql-watch.sh` |
| Rebuild Runner (`run_scripts`) | Drops and creates `section_b`, turns off the identity cache, runs each script, stores the new fingerprint | `sql-watch.sh` |
| Run Logger (`rebuild`) | Writes the step output and the `=== OK` or `=== FAILED` line through `tee` | `sql-watch.sh` |

Level 2 for the Compose file is not applicable: it has two services and no further parts.

**Evidence:** `docker-compose.yml`, `sql-watch.sh`, `scripts/01_section_b.sql`, `scripts/02_storeDb.sql`, `.env.example`, `.gitignore`, `.gitattributes`

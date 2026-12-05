# C4 Level 3: Component, Script Watcher

This diagram zooms into the Script Watcher container. The container has no other parts: it
is one Bash script (`sql-watch.sh`) with four functions. The SQL Server container is shown
outside the boundary because it is a separate container. It is for developers.

```mermaid
flowchart TB
    scripts[("<b>Scripts folder</b><br/>[Container: local folder]")]
    sqlsrv["<b>SQL Server</b><br/>[Container: SQL Server 2022]"]
    log[("<b>Run log</b><br/>[Container: text file]")]
    subgraph watcher ["Script Watcher [Container: Bash script]"]
        loop["<b>Watch Loop</b><br/>[Component: Bash main loop]<br/>Waits for the server, then polls for changes every second"]
        fp["<b>Fingerprint</b><br/>[Component: Bash functions]<br/>Hashes the scripts and reads the stored fingerprint"]
        runner["<b>Rebuild Runner</b><br/>[Component: Bash function run_scripts]<br/>Drops and recreates the database, runs the scripts, stores the fingerprint"]
        logger["<b>Run Logger</b><br/>[Component: Bash function rebuild]<br/>Prints each step and writes it to the run log"]
    end

    loop -->|"Asks for the current and stored fingerprint"| fp
    loop -->|"Starts a rebuild when the fingerprint changed"| logger
    logger -->|"Runs the rebuild through"| runner
    fp -->|"Reads file names and contents using<br/>[file read]"| scripts
    fp -->|"Reads the stored fingerprint using<br/>[sqlcmd, TDS on port 1433]"| sqlsrv
    runner -->|"Drops, recreates and runs the scripts using<br/>[sqlcmd, TDS on port 1433]"| sqlsrv
    logger -->|"Writes the output using<br/>[tee, file write]"| log

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class scripts,sqlsrv,log c4container
    class loop,fp,runner,logger c4component
    style watcher fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

### Script Watcher

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Watch Loop | Component | Bash main loop | Waits until SQL Server answers `SELECT 1`, compares fingerprints, starts a rebuild on change | `sql-watch.sh` |
| Fingerprint | Component | Bash functions with `sha256sum` | Hashes file names and contents in `scripts/`, and reads the `scripts_fingerprint` property from the database | `sql-watch.sh` |
| Rebuild Runner | Component | Bash function `run_scripts` | Drops and creates the database with `SINGLE_USER` and `ROLLBACK IMMEDIATE`, turns off the identity cache, runs each script, stores the new fingerprint | `sql-watch.sh` |
| Run Logger | Component | Bash function `rebuild` | Prints the start time, the step output and the `=== OK` or `=== FAILED` line, through `tee` into the log | `sql-watch.sh` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Watch Loop | Fingerprint | Compares the current and stored fingerprints | Function call |
| Watch Loop | Run Logger | Starts a rebuild when they differ | Function call |
| Run Logger | Rebuild Runner | Runs the rebuild and reports its result | Function call |
| Fingerprint | Scripts folder | Reads the `.sql` files | File read |
| Fingerprint | SQL Server | Reads the stored fingerprint from the database | sqlcmd over TDS on port 1433 |
| Rebuild Runner | SQL Server | Drops, recreates and runs the scripts | sqlcmd over TDS on port 1433 |
| Run Logger | Run log | Writes the output | File write |

No component diagram is needed for the SQL Server container: it runs the stock image and the
repository adds no code to it.

**Evidence:** `sql-watch.sh`, `docker-compose.yml`

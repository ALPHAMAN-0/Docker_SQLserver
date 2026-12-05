# C4 Level 2: Container, Shared SQL Server

This diagram zooms into the Shared SQL Server. It shows the two running containers, the
file and volume stores they use, and the external systems around them. It is for technical people.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]"])
    tools["<b>Database tools</b><br/>[External System]"]
    apps["<b>.NET Applications</b><br/>[External System]"]
    subgraph boundary ["Shared SQL Server [Software System]"]
        sqlsrv["<b>SQL Server</b><br/>[Container: SQL Server 2022 Developer, linux/amd64]<br/>Hosts the section_b and storeDb databases on port 1433"]
        watch["<b>Script Watcher</b><br/>[Container: Bash script in the SQL Server image]<br/>Rebuilds the databases when a script changes"]
        scripts[("<b>Scripts folder</b><br/>[Container: local folder]<br/>The .sql files that define the databases")]
        log[("<b>Run log</b><br/>[Container: text file]<br/>Output of the last rebuild")]
        vol[("<b>Database volume</b><br/>[Container: Docker named volume mssql-data]<br/>Database files")]
    end

    dev -->|"Saves .sql files using<br/>[editor]"| scripts
    tools -->|"Queries the databases using<br/>[TDS on port 1433]"| sqlsrv
    apps -->|"Reads and writes rows using<br/>[TDS on port 1433]"| sqlsrv
    watch -->|"Polls every second and reads the files using<br/>[file read]"| scripts
    watch -->|"Drops, recreates and runs the scripts using<br/>[sqlcmd, TDS on port 1433]"| sqlsrv
    watch -->|"Writes the output of each run using<br/>[file write]"| log
    sqlsrv -->|"Stores database files using<br/>[volume mount]"| vol

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev c4person
    class sqlsrv,watch,scripts,log,vol c4container
    class tools,apps c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer | Person | Not applicable | Saves the SQL files and runs `docker compose up -d` |
| SQL Server | Container | SQL Server 2022 Developer, `linux/amd64` image | Serves the databases on port 1433 |
| Script Watcher | Container | Bash script (`sql-watch.sh`) in the SQL Server image | Watches `scripts/` and rebuilds the databases |
| Scripts folder | Data store | Local folder, mounted into the watcher at `/work/scripts` | Holds `01_section_b.sql` and `02_storeDb.sql` |
| Run log | Data store | Text file `scripts-run.log` | Keeps the output of the last rebuild, including `SELECT` results and `=== OK` or `=== FAILED` |
| Database volume | Data store | Docker named volume `mssql-data` | Keeps the database files across container restarts |
| Database tools | External system | SSMS, DBeaver | Query the databases |
| .NET Applications | External system | ASP.NET Core, EF Core | Use the databases through a connection string |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | Scripts folder | Saves the SQL files | Editor, local file |
| Script Watcher | Scripts folder | Fingerprints the files and reads them to run | File read |
| Script Watcher | SQL Server | Drops, recreates and runs the scripts; reads the stored fingerprint | sqlcmd over TDS on port 1433 (Compose network) |
| Script Watcher | Run log | Writes the output of each run | File write (`tee`) |
| SQL Server | Database volume | Stores database files | Docker volume mount |
| Database tools | SQL Server | Queries the databases | TDS on port 1433 |
| .NET Applications | SQL Server | Reads and writes rows | TDS on port 1433 |

**Evidence:** `docker-compose.yml`, `sql-watch.sh`, `.gitignore`, `README.md`

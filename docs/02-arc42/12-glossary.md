# 12. Glossary

This section defines the terms used in the docs and the code, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. See [docs/04-adr](../04-adr/README.md) |
| amd64 | Intel and AMD 64-bit CPU platform (`linux/amd64` in the Compose file) |
| arc42 | Template for architecture documentation. This folder uses it |
| C4 model | Way of drawing architecture at several zoom levels. See [docs/03-c4-model](../03-c4-model/README.md) |
| Database volume | Docker named volume `mssql-data` that keeps the database files |
| DBeaver | Cross-platform database tool, covered in the README |
| Developer edition | SQL Server edition set with `MSSQL_PID`. Meant for development and testing |
| DB_NAME | Compose variable that names the database the watcher rebuilds (`section_b`) |
| EF Core | Entity Framework Core, the .NET data library used by the applications that connect |
| Fingerprint | Hash of the file names and contents in `scripts/`, stored in `section_b` to detect changes |
| MADR | Markdown Architectural Decision Records, the ADR format used here |
| Rebuild | Drop the database, create it empty and run the scripts again |
| Rosetta | Apple's translator that lets Apple Silicon Macs run amd64 programs |
| Run log | `scripts-run.log`, the output of the last rebuild |
| RTM | Requirements traceability matrix. See [docs/05-rtm](../05-rtm/README.md) |
| SA | The built-in `sa` administrator login. Its password comes from `MSSQL_SA_PASSWORD` |
| Script Watcher | The `sqlserver-watch` container and its `sql-watch.sh` loop |
| section_b | The database rebuilt from `scripts/01_section_b.sql` (no tables yet) |
| SQL Server 2022 | Microsoft's relational database, version 2022, used here as a Linux container |
| sqlcmd | Command-line SQL client. The watcher uses it to run the scripts |
| SSMS | SQL Server Management Studio, a Windows database tool |
| storeDb | The database rebuilt from `scripts/02_storeDb.sql`, with the `Products` table |
| TDS | Tabular Data Stream, the network protocol SQL Server uses on port 1433 |
| UTM | macOS virtual machine app. The README uses a Windows VM in it |
| Volume | See Database volume |
| Watcher | See Script Watcher |

**Evidence:** `README.md`, `docker-compose.yml`, `sql-watch.sh`, `scripts/02_storeDb.sql`

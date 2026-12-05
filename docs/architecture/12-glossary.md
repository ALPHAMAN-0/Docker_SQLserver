# 12. Glossary

| Term | Meaning |
|------|---------|
| SQL Server 2022 | Microsoft's relational database, version 2022, used here as a Linux container |
| Developer edition | SQL Server edition set with `MSSQL_PID`. Meant for development and testing |
| SA | The built-in `sa` administrator login. Its password is `MSSQL_SA_PASSWORD` |
| Docker Compose | Tool that starts the containers listed in `docker-compose.yml` |
| Rosetta | Apple's translator that lets Apple Silicon Macs run amd64 programs |
| amd64 | Intel and AMD 64-bit CPU platform (linux/amd64 in the compose file) |
| sqlcmd | Command-line SQL client. The watcher uses it to run the scripts |
| TDS | Tabular Data Stream, the network protocol SQL Server uses on port 1433 |
| section_b | The database rebuilt from `scripts/01_section_b.sql` |
| storeDb | The database rebuilt from `scripts/02_storeDb.sql`, with `Products` |
| Fingerprint | Hash of the file names and contents in `scripts/`, stored in the database to detect changes |
| Watcher | The `sqlserver-watch` container and its `sql-watch.sh` loop |
| Volume | Docker named volume `mssql-data` that keeps database files |
| EF Core | Entity Framework Core, the .NET data library used by the apps that connect (README) |
| SSMS | SQL Server Management Studio, a Windows database tool |
| DBeaver | Cross-platform database tool, covered in the README |
| UTM | macOS virtual machine app. The README uses a Windows VM in it |
| ADR | Architecture Decision Record, see [docs/adr](../adr/README.md) |
| RTM | Requirements traceability matrix, see [the matrix](../requirements/traceability-matrix.md) |
| arc42 | Template for architecture documentation, used for this folder |

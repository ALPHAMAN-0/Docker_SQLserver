# 9. Architecture decisions

Every significant decision has a MADR record in [docs/04-adr](../04-adr/README.md). Each row links to its record.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-run-sql-server-in-docker-under-rosetta.md) | Run SQL Server 2022 in Docker under Rosetta | accepted | 2026-10-15 |
| [0003](../04-adr/0003-rebuild-database-from-scripts-on-save.md) | Rebuild the databases from scripts on every save | accepted | 2026-10-16 |
| [0004](../04-adr/0004-sa-password-in-env-file.md) | Read the SA password from a local env file | accepted | 2026-10-15 |
| [0005](../04-adr/0005-watcher-as-second-container.md) | Run the file watcher as a second container | accepted | 2026-10-15 |
| [0006](../04-adr/0006-publish-port-1433-on-all-host-addresses.md) | Publish SQL Server port 1433 on all host addresses | accepted | 2026-10-16 |

**Evidence:** `docs/04-adr/`, git history of `docker-compose.yml` and `sql-watch.sh`

# 4. Solution strategy

This section lists the main technology choices and how they meet the quality goals in section 1.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| One server on macOS, Windows and Linux | SQL Server 2022 Developer edition in Docker, platform linux/amd64 | [ADR-0002](../04-adr/0002-run-sql-server-in-docker-under-rosetta.md) |
| Same databases every time | Drop and rebuild the databases from plain SQL files on every save | [ADR-0003](../04-adr/0003-rebuild-database-from-scripts-on-save.md) |
| Keep the SA password out of git | Read `MSSQL_SA_PASSWORD` from a gitignored local env file | [ADR-0004](../04-adr/0004-sa-password-in-env-file.md) |
| Watcher starts with Docker and uses the same `sqlcmd` | Second Compose service from the same image, running `sql-watch.sh` | [ADR-0005](../04-adr/0005-watcher-as-second-container.md) |
| Windows VM can reach the server | Publish port 1433 on all host addresses | [ADR-0006](../04-adr/0006-publish-port-1433-on-all-host-addresses.md) |
| Decisions stay with the code | Record decisions as MADR ADRs in `docs/04-adr/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Persistence across restarts | Named volume `mssql-data` | [§8 Persistence](08-crosscutting-concepts.md#persistence) |
| Easy setup | One Compose file and one watcher script; no application code | [§7 Run](07-deployment-view.md#run) |

The structure is small on purpose: one Compose file, one shell script, two SQL files and an env
template. The repository has no application code.

**Evidence:** `docker-compose.yml`, `sql-watch.sh`, `scripts/01_section_b.sql`, `scripts/02_storeDb.sql`, `.env.example`, `README.md`

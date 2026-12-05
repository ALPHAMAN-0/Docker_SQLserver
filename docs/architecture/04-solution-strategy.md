# 4. Solution strategy

| Choice | Why | Decision record |
|--------|-----|-----------------|
| SQL Server 2022 Developer edition in Docker, amd64 platform | Runs on macOS through Rosetta, Windows and Linux with one setup | [ADR-0002](../adr/0002-run-sql-server-in-docker-under-rosetta.md) |
| Rebuild databases from plain SQL files on every save | Same state each time, no migration tool in the repo | [ADR-0003](../adr/0003-rebuild-database-from-scripts-on-save.md) |
| SA password from a gitignored local env file | Keeps the password out of git | [ADR-0004](../adr/0004-sa-password-in-env-file.md) |
| Watcher as a second container from the same image | Reuses sqlcmd, starts with Docker | [ADR-0005](../adr/0005-watcher-as-second-container.md) |
| Record decisions as ADRs | Keeps the reasons with the code | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

The structure is small on purpose: one compose file, one shell script, two SQL files. There is no application code in this repo.

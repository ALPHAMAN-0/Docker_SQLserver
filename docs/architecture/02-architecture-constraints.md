# 2. Architecture constraints

## Technical constraints

- **No ARM image:** SQL Server has no ARM image. On Apple Silicon the container runs under Rosetta. The compose file sets platform linux/amd64 (see `docker-compose.yml`).
- **Docker required:** the only runtime is Docker Desktop, or Docker Engine with the compose plugin on Linux.
- **Bash in the container:** the watcher runs `sql-watch.sh` with bash, so the file must keep LF line endings. `.gitattributes` forces LF for *.sh files.
- **sqlcmd path:** the scripts call /opt/mssql-tools18/bin/sqlcmd inside the server image.
- **Windows-only connection strings:** LocalDB connection strings (`(localdb)\MSSQLLocalDB`) work only on Windows, so the repo does not use them.

## Organisational constraints

- **Shared server:** the README says the server is shared by all .NET projects, so database names are fixed in the repo (`section_b`, `storeDb`).
- **Developer edition:** the image is set to `MSSQL_PID` = `Developer`. This edition is for development and testing (general SQL Server licensing, inferred).

## Conventions

- **Password:** supplied through the local env file (gitignored). Only `.env.example` with a placeholder is committed.
- **SQL file rules:** `scripts/01_section_b.sql` must not contain `CREATE DATABASE` or `USE`, because the watcher runs it inside `section_b`. `scripts/02_storeDb.sql` uses `USE master` and `GO` itself (see the README).
- **Docs format:** arc42 sections and Nygard-style ADRs, as set out in [docs/README.md](../README.md).

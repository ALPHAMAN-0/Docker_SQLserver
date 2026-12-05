# 2. Architecture constraints

This section lists the limits the design must respect: technical, organisational and the conventions the repository follows.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| SQL Server runs as an amd64 container | SQL Server has no ARM image. On Apple Silicon the container runs under Rosetta. `docker-compose.yml` sets `platform: linux/amd64` |
| Docker is the only runtime | Docker Desktop, or Docker Engine with the Compose plugin on Linux (`README.md`) |
| Bash inside the container | The watcher runs `sql-watch.sh` with bash, so the file must keep LF line endings. `.gitattributes` sets `*.sh text eol=lf` |
| `sqlcmd` comes from the server image | The scripts call `/opt/mssql-tools18/bin/sqlcmd` (`sql-watch.sh`) |
| Image tag `2022-latest` | The image is not pinned to a version (`docker-compose.yml`, see [R6](11-risks-and-technical-debt.md)) |
| LocalDB connection strings work only on Windows | `(localdb)\MSSQLLocalDB` is not used by the repository; the README gives a TCP connection string for the Mac |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| One server shared by all local .NET projects | `README.md` says the server is shared, so the database names `section_b` and `storeDb` are fixed in the repository |
| Developer edition only | `MSSQL_PID` is `Developer` (`docker-compose.yml`). This edition is for development and testing (general SQL Server licensing, inferred) |

## Conventions

| Convention | Background / evidence |
|------------|-----------------------|
| The SA password comes from a local env file | `.env` is gitignored; only `.env.example` with a placeholder is committed (`.gitignore`, `.env.example`) |
| `scripts/01_section_b.sql` has no `CREATE DATABASE` or `USE` | The watcher already runs the file inside `section_b` (the file's header comment) |
| `scripts/02_storeDb.sql` uses `USE master` and `GO` itself | It creates and switches to its own database (`scripts/02_storeDb.sql`) |
| Decisions are recorded as MADR ADRs | The format is set in [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Commit style | Short imperative or descriptive subjects, for example "Refactor SQL scripts: ..." (git history) |

**Evidence:** `docker-compose.yml`, `.gitattributes`, `.gitignore`, `.env.example`, `sql-watch.sh`, `scripts/01_section_b.sql`, `scripts/02_storeDb.sql`, `README.md`

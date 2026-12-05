# Requirements Traceability Matrix

The requirements come from the repository `README.md` (FR-01 to FR-10, NFR-01, NFR-02) and from behaviour that the code clearly implements (marked `Inferred from code`, NFR-03 to NFR-05, FR-11). They were traced against the code at commit `39b8e33` on 2026-12-06. The repository has no issues, no requirements documents and no test files, and no CI workflow. Every row therefore has no automated test.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Start SQL Server and the watcher with `docker compose up -d` | `README.md` | [§6 First start](../02-arc42/06-runtime-view.md#first-start), [C4 Level 2](../03-c4-model/02-container.md) | `docker-compose.yml` | None (no automated test) | Implemented |
| FR-02 | Read the SA password from the local env file through `MSSQL_SA_PASSWORD`, and stop if it is missing | `README.md` | [§7 Environment variables](../02-arc42/07-deployment-view.md#environment-variables), [ADR-0004](../04-adr/0004-sa-password-in-env-file.md) | `docker-compose.yml`, `.env.example` | None (no automated test) | Implemented |
| FR-03 | Publish port 1433 on all host addresses, so local tools and the Windows VM in UTM can connect | `README.md` | [§3 Technical context](../02-arc42/03-context-and-scope.md#technical-context), [ADR-0006](../04-adr/0006-publish-port-1433-on-all-host-addresses.md) | `docker-compose.yml` | None (no automated test) | Unverified |
| FR-04 | Keep all databases in the `mssql-data` volume across container restarts and rebuilds | `README.md` | [§7 Host and ports](../02-arc42/07-deployment-view.md#host-and-ports), [§8 Persistence](../02-arc42/08-crosscutting-concepts.md#persistence) | `docker-compose.yml` | None (no automated test) | Implemented |
| FR-05 | Rebuild `section_b` from `scripts/` when a `.sql` file there is saved | `README.md` | [§5 Level 2](../02-arc42/05-building-block-view.md#level-2-script-watcher), [ADR-0003](../04-adr/0003-rebuild-database-from-scripts-on-save.md) | `sql-watch.sh`, `scripts/01_section_b.sql` | None (no automated test) | Implemented |
| FR-06 | Skip the rebuild on start when the scripts already match the database | `README.md` | [§6 First start](../02-arc42/06-runtime-view.md#first-start), [§8 Persistence](../02-arc42/08-crosscutting-concepts.md#persistence) | `sql-watch.sh` | None (no automated test) | Implemented |
| FR-07 | Write each run to `scripts-run.log`, with the `SELECT` results and an `=== OK` or `=== FAILED` line | `README.md` | [§8 Logging](../02-arc42/08-crosscutting-concepts.md#logging) | `sql-watch.sh`, `scripts/02_storeDb.sql` | None (no automated test) | Implemented |
| FR-08 | Build `storeDb` with a `Products` table and 5 sample rows on every save | `README.md` | [§5 Level 1](../02-arc42/05-building-block-view.md#level-1-whitebox-of-the-whole-system), [C4 Level 4](../03-c4-model/04-code.md) | `scripts/02_storeDb.sql` | None (no automated test) | Implemented |
| FR-09 | Start both containers again when Docker Desktop starts | `README.md` | [§7 Restart behaviour](../02-arc42/07-deployment-view.md#restart-behaviour), [§11 R5](../02-arc42/11-risks-and-technical-debt.md) | `docker-compose.yml` (`restart: unless-stopped`) | None (no automated test) | Partial |
| FR-10 | If a script fails, the run stops, the log shows `=== FAILED`, and the next save or start runs the rebuild again | `README.md` | [§6 Saving a script file](../02-arc42/06-runtime-view.md#saving-a-script-file), [§8 Error handling](../02-arc42/08-crosscutting-concepts.md#error-handling) | `sql-watch.sh` | None (no automated test) | Implemented |
| FR-11 | Identity values in the rebuilt databases do not jump after a server restart | `sql-watch.sh` (comment; Inferred from code) | [§8 Persistence](../02-arc42/08-crosscutting-concepts.md#persistence) | `sql-watch.sh`, `scripts/02_storeDb.sql` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Run on macOS (Apple Silicon through Rosetta), Windows with WSL 2 and Linux with the same commands | `README.md` | [§2 Technical constraints](../02-arc42/02-architecture-constraints.md#technical-constraints), [ADR-0002](../04-adr/0002-run-sql-server-in-docker-under-rosetta.md) | `docker-compose.yml` (platform linux/amd64) | None (no automated test) | Unverified |
| NFR-02 | Keep the SA password out of git | `README.md` | [§8 Authentication and access](../02-arc42/08-crosscutting-concepts.md#authentication-and-access), [ADR-0004](../04-adr/0004-sa-password-in-env-file.md) | `.gitignore`, `.env.example` | None (no automated test) | Partial |
| NFR-03 | Start the watcher only after SQL Server answers queries | Inferred from code | [§6 First start](../02-arc42/06-runtime-view.md#first-start) | `docker-compose.yml` (`depends_on`), `sql-watch.sh` | None (no automated test) | Implemented |
| NFR-04 | Write log timestamps in the time zone set by `TZ`, default UTC | Inferred from code | [§8 Logging](../02-arc42/08-crosscutting-concepts.md#logging) | `docker-compose.yml`, `.env.example` | None (no automated test) | Implemented |
| NFR-05 | Keep `*.sh` files with LF line endings, so bash runs in the Linux container on any checkout | Inferred from code | [§2 Technical constraints](../02-arc42/02-architecture-constraints.md#technical-constraints) | `.gitattributes`, `sql-watch.sh` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 16 (11 FR, 5 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 12 / 2 / 0 / 2 / 0 |

## Gaps

- **No automated test:** all 16 requirements. The repository has no test files and no CI workflow. A smoke test that runs `sqlcmd` against `section_b` after a rebuild would cover FR-05, FR-06 and FR-10 (see [R7](../02-arc42/11-risks-and-technical-debt.md)).
- **Partial:** FR-09. The README says both containers start whenever Docker Desktop starts. With `restart: unless-stopped`, containers stopped with `docker compose stop` stay stopped after a Docker restart (see [R5](../02-arc42/11-risks-and-technical-debt.md)).
- **Partial:** NFR-02. The `.env` file is gitignored, but the password is passed to `sqlcmd` as a process argument ([R3](../02-arc42/11-risks-and-technical-debt.md)), and port 1433 is open on the local network ([R2](../02-arc42/11-risks-and-technical-debt.md)).
- **Stated but not implemented:** none found.
- **Unverified:** FR-03 and NFR-01 depend on Docker Desktop, the UTM network and Rosetta, which static reading cannot run or confirm.

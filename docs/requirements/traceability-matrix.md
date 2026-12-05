# Requirements traceability matrix

Last reviewed: 2026-12-05.

**Source:** the requirements come from the repo `README.md` and are backed by the compose file and scripts. There are no issues, no requirements documents and no test files in the repo. Requirements marked `Inferred from code` are not stated in the README.

**Status legend**

- `Implemented`: the code or config is there, and it matches the README on static reading.
- `Partial`: the code is there, but it does not fully meet the requirement.
- `Not implemented`: described in the docs but missing in the code.
- `Unverified`: depends on the host, Docker Desktop or another machine, so static reading cannot confirm it.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Start SQL Server and the watcher with `docker compose up -d` | README.md | [§6](../architecture/06-runtime-view.md), [§7](../architecture/07-deployment-view.md) | `docker-compose.yml` | `None (no automated test)` | Implemented |
| FR-02 | Read the SA password from the local env file through `MSSQL_SA_PASSWORD`, and stop if it is missing | README.md | [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-sa-password-in-env-file.md) | `docker-compose.yml`, `.env.example` | `None (no automated test)` | Implemented |
| FR-03 | Publish port 1433 on all host addresses, so local tools and the UTM Windows VM can connect | README.md | [§3](../architecture/03-context-and-scope.md), [§7](../architecture/07-deployment-view.md) | `docker-compose.yml` | `None (no automated test)` | Unverified |
| FR-04 | Keep all databases in the `mssql-data` volume across container restarts and rebuilds | README.md | [§7](../architecture/07-deployment-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `docker-compose.yml` | `None (no automated test)` | Implemented |
| FR-05 | Rebuild `section_b` from `scripts/` when a `.sql` file there is saved | README.md | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-rebuild-database-from-scripts-on-save.md) | `sql-watch.sh`, `scripts/01_section_b.sql` | `None (no automated test)` | Implemented |
| FR-06 | Skip the rebuild on start when the scripts already match the database | README.md | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `sql-watch.sh` | `None (no automated test)` | Implemented |
| FR-07 | Write each run to scripts-run.log, with the `SELECT` results and an `=== OK` or `=== FAILED` line | README.md | [§8](../architecture/08-crosscutting-concepts.md) | `sql-watch.sh`, `scripts/02_storeDb.sql` | `None (no automated test)` | Implemented |
| FR-08 | Build `storeDb` with a `Products` table and 5 sample rows on every save | README.md | [§5](../architecture/05-building-block-view.md) | `scripts/02_storeDb.sql` | `None (no automated test)` | Implemented |
| FR-09 | Start both containers again when Docker Desktop starts | README.md | [§7](../architecture/07-deployment-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `docker-compose.yml` (`restart: unless-stopped`) | `None (no automated test)` | Partial |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Run on macOS (Apple Silicon through Rosetta), Windows with WSL 2 and Linux with the same commands | README.md | [§2](../architecture/02-architecture-constraints.md), [ADR-0002](../adr/0002-run-sql-server-in-docker-under-rosetta.md) | `docker-compose.yml` (platform linux/amd64) | `None (no automated test)` | Unverified |
| NFR-02 | Keep the SA password out of git | README.md | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-sa-password-in-env-file.md) | `.gitignore`, `.env.example` | `None (no automated test)` | Partial |
| NFR-03 | Start the watcher only after SQL Server answers queries | Inferred from code | [§6](../architecture/06-runtime-view.md) | `docker-compose.yml` (`depends_on`), `sql-watch.sh` | `None (no automated test)` | Implemented |
| NFR-04 | Write log timestamps in the time zone set by `TZ`, default UTC | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `docker-compose.yml`, `.env.example` | `None (no automated test)` | Implemented |

## Coverage summary

- Requirements: 9 functional (FR) and 4 non-functional (NFR), 13 in total.
- With automated tests: 0 of 13.
- Status: 9 Implemented, 2 Partial (FR-09, NFR-02), 2 Unverified (FR-03, NFR-01), 0 Not implemented.

## Gaps

**Requirements without tests**

- All 13 requirements have no automated test, because the repo has no test files and no CI workflow.

**Partial or missing requirements**

- FR-09: the README says both containers start whenever Docker Desktop starts. With `restart: unless-stopped`, containers that were stopped with `docker compose stop` stay stopped (risk R5).
- NFR-02: the password is passed to `sqlcmd` as an argument (risk R3), and the port is open on the network (risk R2).

**Documented features missing from the code**

- None found in this repo. The `dotnet new efmvc` template and the DBeaver and SSMS steps are in the README, but they depend on other repos or on external tools.

**Unverified in static reading**

- FR-03 and NFR-01 depend on Docker Desktop, UTM networking and Rosetta, which this review could not run.

---
status: accepted
date: 2026-10-15
decision-makers: project maintainers
---

# Run SQL Server 2022 in Docker under Rosetta

## Context and Problem Statement

The repository gives .NET developers one SQL Server for local work. Developers use macOS,
including Apple Silicon Macs, and also Windows and Linux. SQL Server has no ARM image, so
the server must run as an amd64 container. How should every developer get the same server
on all three operating systems?

## Decision Drivers

* Developers on Apple Silicon Macs must be able to run the server.
* The same commands must work on macOS, Windows (WSL 2) and Linux.
* Setup must take one command after the password is set.

## Considered Options

* SQL Server 2022 Developer edition in Docker, image `mcr.microsoft.com/mssql/server:2022-latest`, platform linux/amd64
* Install SQL Server directly on the Mac
* Use Windows LocalDB

## Decision Outcome

Chosen option: "SQL Server 2022 Developer edition in Docker, platform linux/amd64", because it
is the only option that runs the same way on all three operating systems. Docker Desktop runs
the amd64 image through Rosetta on Apple Silicon.

### Consequences

* Good, because one command (`docker compose up -d`) starts the same server on all three operating systems.
* Good, because all projects that use the repository share one server and one set of sample databases.
* Bad, because the server runs under emulation on Apple Silicon. The cost is not measured in the repository (inferred).
* Bad, because the Developer edition is for development and testing only (general SQL Server licensing, inferred).

### Confirmation

`docker-compose.yml` sets `platform: linux/amd64`, the image tag and `MSSQL_PID: "Developer"`.
Compliance is checked by reading the compose file. No automated test exists.

## Pros and Cons of the Options

### Install SQL Server directly on the Mac

* Good, because there is no container layer.
* Bad, because SQL Server does not run natively on macOS (inferred).

### Use Windows LocalDB

* Good, because it is built into Windows development tools.
* Bad, because the README says LocalDB connection strings only work on Windows, so Mac users would not have it.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`docker-compose.yml` (first added in commit `d00fa4b`, 2026-10-15, with the Rosetta comment
on the platform line), `README.md`. The original reasoning was not recorded; points marked
(inferred) are reconstructed.

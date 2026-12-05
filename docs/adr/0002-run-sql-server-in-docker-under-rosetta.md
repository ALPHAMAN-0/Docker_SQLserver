# ADR-0002: Run SQL Server 2022 in Docker under Rosetta

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The repo serves .NET developers on macOS, including Apple Silicon Macs. The compose file says SQL Server has no ARM image. The README says Docker Desktop runs amd64 images through Rosetta on Apple Silicon. The same setup must also work on Windows (WSL 2) and Linux.

## Decision

We run the mcr.microsoft.com/mssql/server:2022-latest image in Docker, with `MSSQL_PID` set to `Developer` and the platform set to linux/amd64 in `docker-compose.yml`.

## Alternatives Considered

### Alternative 1: Install SQL Server directly on the Mac
- **Pros**: no container layer.
- **Cons**: (inferred) SQL Server does not run natively on macOS.
- **Why not**: (inferred) there is no macOS build to install.

### Alternative 2: Use Windows LocalDB
- **Pros**: built into Windows development tools.
- **Cons**: the README says LocalDB connection strings only work on Windows.
- **Why not**: Mac users would not have it.

## Consequences

### Positive
- One command starts the same server on all three operating systems.
- All projects that use the repo share one server and one set of sample databases.

### Negative
- The server runs under emulation on Apple Silicon. The cost is not measured in the repo (inferred).

### Risks
- The `2022-latest` tag can change under the same name.
- The Developer edition is for development and testing (general SQL Server licensing, inferred).

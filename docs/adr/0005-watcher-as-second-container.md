# ADR-0005: Run the file watcher as a second container

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The watcher needs bash and sqlcmd. It must run whenever Docker runs, and it must behave the same on macOS, Windows and Linux. The sql-watch.sh script calls /opt/mssql-tools18/bin/sqlcmd, which is inside the SQL Server image.

## Decision

`docker-compose.yml` defines a second service, `sqlserver-watch`. It uses the same image, mounts the repo folder at /work, runs as `root`, and starts `sql-watch.sh` as its entrypoint.

## Alternatives Considered

### Alternative 1: Run the watcher on the host with a shell or PowerShell script
- **Pros**: no extra container.
- **Cons**: must be started by hand, and differs per OS.
- **Why not**: (inferred) the README wants one command and an automatic start with Docker Desktop. A host script gives neither.

### Alternative 2: Use a separate image with sqlcmd installed
- **Pros**: smaller image.
- **Cons**: one more image to maintain.
- **Why not**: (inferred) reusing the server image needs no new image.

## Consequences

### Positive
- One image is used, so the sqlcmd version matches the server.
- The watcher starts with the server.

### Negative
- A second copy of a large image runs.
- The watcher runs as `root` with write access to the repo folder.

### Risks
- A root process writes into the host folder. See risk R4 in [the risks file](../architecture/11-risks-and-technical-debt.md).

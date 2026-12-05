# ADR-0003: Rebuild the databases from scripts on every save

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

Developers want a clean database that matches a few plain SQL files, without a migration tool in the repo. `sql-watch.sh` drops and recreates `section_b` and `storeDb` whenever a file in `scripts/` changes. The comments in `scripts/01_section_b.sql` and `scripts/02_storeDb.sql` warn that every save erases the data in those databases.

## Decision

When any file in `scripts/` changes, the watcher drops the database, creates it empty, and runs every .sql file in name order.

## Alternatives Considered

### Alternative 1: Incremental migrations (EF Core migrations or DbUp)
- **Pros**: keeps data between changes.
- **Cons**: more steps for each change. The developer must manage migration history.
- **Why not**: (inferred) the README leaves EF Core migrations to each project. This repo keeps only the simple rebuild rule.

### Alternative 2: Restore a backup on each start
- **Pros**: keeps seed data.
- **Cons**: needs backup files in the repo.
- **Why not**: (inferred) the repo has no backup files.

## Consequences

### Positive
- The same SQL files always give the same databases.
- No stale schema is left behind.

### Negative
- Every save erases data that apps wrote. Rows to keep must be `INSERT`s in the scripts.

### Risks
- A developer who saves while an app writes data loses that data. The README warns about this.

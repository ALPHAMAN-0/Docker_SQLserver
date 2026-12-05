---
status: accepted
date: 2026-10-16
decision-makers: project maintainers
---

# Rebuild the databases from scripts on every save

## Context and Problem Statement

Developers want a clean database that matches a few plain SQL files, without a migration tool
in the repository. When is the database rebuilt, and what happens to data that applications
wrote into it?

## Decision Drivers

* The same SQL files must always give the same databases.
* No migration tool is kept in the repository.
* A save in the editor should be enough to get the new state.

## Considered Options

* Drop, create empty and run every `.sql` file in name order on every save
* Run the idempotent scripts on every start (the first version, 2026-10-15, replaced on 2026-10-16)
* Incremental migrations (EF Core migrations or DbUp)
* Restore a backup on each start

## Decision Outcome

Chosen option: "Drop, create empty and run every `.sql` file in name order on every save",
because it gives a clean, repeatable database from plain SQL files with no migration history
to manage.

### Consequences

* Good, because the same SQL files always give the same databases.
* Good, because no stale schema is left behind.
* Bad, because every save erases data that applications wrote. Rows to keep must be `INSERT`s in the scripts.
* Bad, because a developer who saves while an app writes data loses that data. The README warns about this.

### Confirmation

`sql-watch.sh` runs `DROP DATABASE` and `CREATE DATABASE` before it runs the scripts. The
scripts `scripts/01_section_b.sql` and `scripts/02_storeDb.sql` carry comments that warn about
the erase. Compliance is checked by reading the watcher script. No automated test exists.

## Pros and Cons of the Options

### Incremental migrations (EF Core migrations or DbUp)

* Good, because data is kept between changes.
* Bad, because each change needs more steps, and the developer must manage the migration history.
* Neutral, because the README leaves EF Core migrations to each project (inferred reason for not using them here).

### Restore a backup on each start

* Good, because seed data is kept.
* Bad, because backup files would need to live in the repository. The repository has none (inferred reason).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`sql-watch.sh` (added in commit `0ee13dc`, 2026-10-16), `scripts/01_section_b.sql`,
`scripts/02_storeDb.sql`, `README.md`. In the first commit `d00fa4b` (2026-10-15) the scripts
ran on every `docker compose up` and had to use `IF NOT EXISTS`. That option is listed above
because it was the earlier design. The original reasoning was not recorded; points marked
(inferred) are reconstructed.

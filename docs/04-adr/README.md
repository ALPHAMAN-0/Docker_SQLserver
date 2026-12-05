# Architecture Decision Records

This folder records the significant technical decisions of the shared SQL Server setup in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.
Template: [template.md](template.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-run-sql-server-in-docker-under-rosetta.md) | Run SQL Server 2022 in Docker under Rosetta | accepted | 2026-10-15 |
| [0003](0003-rebuild-database-from-scripts-on-save.md) | Rebuild the databases from scripts on every save | accepted | 2026-10-16 |
| [0004](0004-sa-password-in-env-file.md) | Read the SA password from a local env file | accepted | 2026-10-15 |
| [0005](0005-watcher-as-second-container.md) | Run the file watcher as a second container | accepted | 2026-10-15 |
| [0006](0006-publish-port-1433-on-all-host-addresses.md) | Publish SQL Server port 1433 on all host addresses | accepted | 2026-10-16 |

Dates are the earliest git evidence for each decision. ADRs 0002 to 0006 were backfilled from
the code on 2026-12-05 and converted to MADR on 2026-12-06. ADR 0006 was added on 2026-12-06.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and commit it with the code change (or open a pull request with it).
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.

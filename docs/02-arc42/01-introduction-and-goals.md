# 1. Introduction and goals

This section says what the shared SQL Server is for, which features it has and what matters most to its users.

## Requirements overview

The repository gives .NET developers one SQL Server 2022 for local projects. Its main features:

- `docker compose up -d` starts the server and a watcher container ([FR-01](../05-rtm/README.md#functional-requirements)).
- The `section_b` and `storeDb` databases are rebuilt from `scripts/` whenever a script is saved ([FR-05](../05-rtm/README.md#functional-requirements), [FR-08](../05-rtm/README.md#functional-requirements)).
- Each run is written to `scripts-run.log`, with `=== OK` or `=== FAILED` ([FR-07](../05-rtm/README.md#functional-requirements), [FR-10](../05-rtm/README.md#functional-requirements)).
- Databases are kept in the `mssql-data` volume across restarts ([FR-04](../05-rtm/README.md#functional-requirements)).
- The same setup works on macOS (Apple Silicon through Rosetta), Windows with WSL 2 and Linux ([NFR-01](../05-rtm/README.md#non-functional-requirements)).

The full list is in the [RTM](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal | Motivation | Requirement |
|----------|--------------|------------|-------------|
| 1 | Easy setup (usability) | One command starts the server after the password is set (README) | FR-01 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 2 | Repeatable state (reliability) | The same SQL files always give the same databases; the rebuild rule is in `sql-watch.sh` | FR-05 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 3 | Data persistence (reliability) | The named volume keeps databases across restarts (`docker-compose.yml`) | FR-04 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 4 | Secret safety (security) | The SA password stays out of git (`.gitignore`, `.env.example`) | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Developer | A working SQL Server, and a database that matches the SQL files |
| Maintainer | The compose file, the watcher script and the README stay in step |
| .NET application developer | The connection details in the README stay correct for their projects (inferred) |

**Evidence:** `README.md`, `docker-compose.yml`, `sql-watch.sh`, `scripts/01_section_b.sql`, `scripts/02_storeDb.sql`, `.gitignore`

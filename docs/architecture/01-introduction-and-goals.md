# 1. Introduction and goals

## Purpose

The repo gives .NET developers one shared SQL Server for their local projects. One `docker compose up -d` starts the server. It then builds the `section_b` database from `scripts/01_section_b.sql`, and `storeDb` from `scripts/02_storeDb.sql`. Each save of a script file rebuilds the databases.

## Key features

- SQL Server 2022 (Developer edition) in a Docker container, port 1433.
- Automatic rebuild of `section_b` and `storeDb` when a file in `scripts/` changes.
- Run log in scripts-run.log, with `=== OK` or `=== FAILED` for each run.
- Databases kept in the `mssql-data` volume.
- Setup on macOS (Apple Silicon through Rosetta), Windows with WSL 2, and Linux, as the README describes.

## Quality goals

1. **Easy setup:** one command after the env file is set up.
2. **Repeatable state:** the same SQL files always give the same databases.
3. **Data persistence:** databases survive container restarts and rebuilds.
4. **Secret safety:** the SA password is never committed to git.

## Stakeholders

| Role | Interest |
|------|----------|
| Developer who uses the repo | Gets a working SQL Server and a database that matches the SQL files |
| Repository maintainers | Keep the compose file, the watcher script and the README in step |
| .NET projects that connect to it | Need the connection details in the README to stay correct (inferred) |

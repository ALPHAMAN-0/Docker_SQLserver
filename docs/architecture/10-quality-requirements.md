# 10. Quality requirements

## Quality tree

- **Usability**
  - One command to start (`docker compose up -d`)
  - Rebuild on save, no manual SQL step
- **Reliability**
  - Data kept in a volume across restarts
  - Rebuild skipped when nothing changed
  - Failed runs show `=== FAILED` in the log
- **Portability**
  - macOS (Apple Silicon through Rosetta), Windows with WSL 2, Linux
- **Security**
  - SA password kept out of git

## Quality scenarios

| ID | Quality | Scenario | Measure | Evidence in repo |
|----|---------|----------|---------|------------------|
| QS-01 | Security | Developer runs `docker compose up` without setting the password | Compose stops with a message that names `MSSQL_SA_PASSWORD` | `docker-compose.yml` (`:?` error text) |
| QS-02 | Reliability | Developer restarts Docker with unchanged scripts | No rebuild, data kept | `sql-watch.sh` (fingerprint check) |
| QS-03 | Usability | Developer saves a script file | Rebuild starts within about 2 s (inferred from a 1 s poll and a 1 s settle delay) | `sql-watch.sh` |
| QS-04 | Reliability | A script has an SQL error | Log shows `=== FAILED`, and the next start rebuilds again | `sql-watch.sh` |
| QS-05 | Portability | Developer on Apple Silicon starts the server | Container starts under Rosetta | `docker-compose.yml` (platform linux/amd64), not tested |

No timing or load measurements exist in the repo. QS-03 is an estimate from the script.

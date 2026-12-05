# 7. Deployment view

## Build

Not applicable: there is no Dockerfile. Both services use the prebuilt image mcr.microsoft.com/mssql/server:2022-latest.

## Run

```mermaid
flowchart TB
  env["local .env file with the SA password"] --> compose["docker compose up -d"]
  compose --> img["pull mcr.microsoft.com/mssql/server 2022-latest"]
  img --> s["sqlserver container on linux/amd64"]
  s --> vol[("mssql-data volume")]
  s --> w["sqlserver-watch container"]
  repo["repo folder mounted at /work"] --> w
  w --> log["scripts-run.log in repo folder"]
```

## Host and ports

- Host: any machine that runs Docker Desktop (macOS, Windows with WSL 2) or Docker Engine (Linux).
- Port 1433 is published with `"1433:1433"`, so it listens on all host addresses.
- The compose project is named `sqlserver`. The containers are `sqlserver` and `sqlserver-watch`.

## Restart behaviour

Both services set `restart: unless-stopped`. See risk R5 in [11](11-risks-and-technical-debt.md) for what this means after `docker compose stop`.

## Environment variables

Names only. Values are never copied into the docs.

| Variable | Used by | Set where | Notes |
|----------|---------|-----------|-------|
| `MSSQL_SA_PASSWORD` | Both services | Local env file | Required. Compose stops with a message if it is missing |
| `ACCEPT_EULA` | sqlserver | Compose file | Fixed to `Y` |
| `MSSQL_PID` | sqlserver | Compose file | Fixed to `Developer` |
| `DB_NAME` | sqlserver-watch | Compose file | Fixed to `section_b` |
| `TZ` | sqlserver-watch | Local env file, optional | Time zone for log timestamps. Defaults to `UTC` |

# 7. Deployment view

This section says how the system is built, started and configured on a developer machine. The deployment diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Build

Not applicable: there is no Dockerfile. Both services use the prebuilt image `mcr.microsoft.com/mssql/server:2022-latest`.

## Run

Run the steps in the README "Setup" section:

```sh
cp .env.example .env          # then set MSSQL_SA_PASSWORD in .env
docker compose up -d
```

```mermaid
flowchart TB
  env["local .env file with MSSQL_SA_PASSWORD"] --> compose["docker compose up -d"]
  compose --> img["pull mcr.microsoft.com/mssql/server 2022-latest"]
  img --> s["SQL Server container on linux/amd64"]
  s --> vol[("mssql-data volume")]
  s --> w["Script Watcher container"]
  repo["repository folder mounted at /work"] --> w
  w --> log["scripts-run.log in the repository folder"]
```

## Host and ports

- Host: any machine that runs Docker Desktop (macOS, Windows with WSL 2) or Docker Engine (Linux).
- Port 1433 is published with `"1433:1433"`, so it listens on all host addresses ([ADR-0006](../04-adr/0006-publish-port-1433-on-all-host-addresses.md)).
- The Compose project is named `sqlserver`. The containers are `sqlserver` and `sqlserver-watch`.
- Environments: only the local developer environment is defined. No staging or production setup exists in the repository.

## Restart behaviour

Both services set `restart: unless-stopped`. After `docker compose stop`, the containers stay stopped when Docker restarts. This contradicts the README (see [R5](11-risks-and-technical-debt.md)).

## Environment variables

Names only. Values are never copied into the docs.

| Variable | Used by | Set where | Required | Purpose |
|----------|---------|-----------|----------|---------|
| `MSSQL_SA_PASSWORD` | SQL Server and Script Watcher | Local `.env` file | Yes | SA password. Compose stops with a message if it is missing |
| `TZ` | Script Watcher | Local `.env` file | No | Time zone for log timestamps. Defaults to `UTC` |
| `ACCEPT_EULA` | SQL Server | `docker-compose.yml` | Fixed | Fixed to `Y` |
| `MSSQL_PID` | SQL Server | `docker-compose.yml` | Fixed | Fixed to `Developer` |
| `DB_NAME` | Script Watcher | `docker-compose.yml` | Fixed | Fixed to `section_b` |

**Evidence:** `docker-compose.yml`, `.env.example`, `.gitignore`, `README.md`

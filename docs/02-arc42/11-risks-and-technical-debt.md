# 11. Risks and technical debt

This section lists the real risks found in the code, highest priority first. No secret values are recorded here.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R1 | Each save deletes and recreates both databases | `sql-watch.sh` (`DROP DATABASE`), README | Rows added by applications are lost on every save | Keep needed rows as `INSERT`s in the scripts (the README says so). Keep long-lived data in a database this watcher does not rebuild |
| R2 | Port 1433 is published on all host addresses, and the `sa` login is the only login | `docker-compose.yml` (`"1433:1433"`), [ADR-0006](../04-adr/0006-publish-port-1433-on-all-host-addresses.md). Before commit `0ee13dc` the port was bound to `127.0.0.1` | Anyone on the same network can try to log in | Use a strong password (README). Bind to `127.0.0.1` when the UTM VM is not needed, or add a firewall rule. Add a non-`sa` login for daily use |
| R3 | The password is passed as a `sqlcmd -P` argument in `sql-watch.sh` and in the health check | `sql-watch.sh`, `docker-compose.yml` | Visible in the process list inside the container | Pass it with the `SQLCMDPASSWORD` environment variable instead (inferred: sqlcmd supports it) |
| R4 | The watcher runs as `root` and mounts the whole repository folder at `/work` | `docker-compose.yml` (`user: root`, `./:/work`), [ADR-0005](../04-adr/0005-watcher-as-second-container.md) | It can write any file in the repository folder | Mount only `scripts/` read-only, and a separate path for the log |
| R5 | `restart: unless-stopped` with a README that promises a restart with Docker Desktop | `docker-compose.yml`, `README.md` ("Start / stop") | After `docker compose stop`, the containers stay stopped when Docker restarts. The README statement is then wrong | Correct the README, or say to run `docker compose up -d` after a stop |
| R6 | Image tag `2022-latest` | `docker-compose.yml` | The image can change under the same name | Pin to a specific 2022 tag |
| R7 | No automated tests and no CI workflow | Repository file list: no test files and no CI workflow folder | Breaking changes to the Compose file or the script are found by hand | Add a smoke test that runs `sqlcmd` against `section_b` after a rebuild |
| R8 | The `Developer` edition is for development and testing | `docker-compose.yml` (`MSSQL_PID`) | Not suitable for production use | Use it only for local development, as the README describes |

Technical debt: no other items were found. The README has one statement that the code does not match (R5).

**Evidence:** `docker-compose.yml`, `sql-watch.sh`, `README.md`, `.gitignore`

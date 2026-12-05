# 11. Risks and technical debt

| ID | Risk seen in the code | Effect | Suggested mitigation |
|----|----------------------|--------|----------------------|
| R1 | Each save deletes and recreates both databases (`sql-watch.sh`) | Rows added by apps are lost on every save | Keep needed rows as `INSERT`s in the scripts (the README says so). Keep long-lived data in a database this watcher does not rebuild |
| R2 | Port 1433 is published on all host addresses, with the `sa` login (`docker-compose.yml`) | Anyone on the same network can try to log in | Use a strong password (README). Consider binding to `127.0.0.1` when the UTM VM is not needed, or a firewall rule. Add a non-`sa` login for daily use |
| R3 | The password is passed as a `sqlcmd -P` argument in `sql-watch.sh` and in the healthcheck | Visible in the process list inside the container | Pass it with the `SQLCMDPASSWORD` environment variable instead (inferred: sqlcmd supports it) |
| R4 | The watcher runs as `root` and mounts the whole repo folder at /work | It can write any file in the repo folder | Mount only `scripts/` read-only, and a separate path for the log |
| R5 | `restart: unless-stopped` (`docker-compose.yml`) and the README says both containers start whenever Docker Desktop starts | After `docker compose stop`, the containers stay stopped when Docker restarts. The README statement is then wrong | Correct the README, or say to run `docker compose up -d` after a stop |
| R6 | Image tag `2022-latest` (`docker-compose.yml`) | The image can change under the same name | Pin to a specific 2022 tag |
| R7 | No automated tests and no CI workflow in the repo | Breaking changes to the compose file or the script are found by hand | Add a smoke test that runs `sqlcmd` against `section_b` after a rebuild |
| R8 | The `Developer` edition is for development and testing (inferred from general SQL Server licensing) | Not suitable for production use | Use it only for local development, as the README describes |

Technical debt: none found beyond the items above. The README has one statement that the code does not match (R5).

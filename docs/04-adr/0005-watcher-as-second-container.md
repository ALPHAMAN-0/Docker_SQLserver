---
status: accepted
date: 2026-10-15
decision-makers: project maintainers
---

# Run the file watcher as a second container

## Context and Problem Statement

The watcher needs bash and `sqlcmd`, must run whenever Docker runs, and must behave the same
on macOS, Windows and Linux. Where should the watcher run?

## Decision Drivers

* The watcher starts automatically with Docker, with no extra step.
* The `sqlcmd` version must match the server.
* Behaviour must be the same on all three operating systems.

## Considered Options

* A second Compose service from the same SQL Server image, running `sql-watch.sh`
* A shell or PowerShell script on the host
* A separate image with `sqlcmd` installed

## Decision Outcome

Chosen option: "A second Compose service from the same SQL Server image, running `sql-watch.sh`",
because it starts with Docker, uses the same `sqlcmd` as the server, and behaves the same on
every operating system without a new image.

### Consequences

* Good, because one image is used, so the `sqlcmd` version matches the server.
* Good, because the watcher starts with the server.
* Bad, because a second copy of a large image runs.
* Bad, because the watcher runs as `root` with write access to the repository folder (see [R4](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`docker-compose.yml` defines the `sqlserver-watch` service with the same image, the `./:/work`
mount and `entrypoint` set to `sql-watch.sh`. Compliance is checked by reading the compose
file. No automated test exists.

## Pros and Cons of the Options

### A shell or PowerShell script on the host

* Good, because there is no extra container.
* Bad, because it must be started by hand and differs per operating system.
* Bad, because it gives neither one command nor an automatic start with Docker Desktop (inferred reason for not using it here).

### A separate image with `sqlcmd` installed

* Good, because the image can be smaller.
* Bad, because one more image has to be maintained.
* Neutral, because reusing the server image needs no new image (inferred reason for not using it here).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`docker-compose.yml`, `sql-watch.sh`. The first version (commit `d00fa4b`, 2026-10-15) ran
the scripts once in a second container named `sqlserver-init` and then exited. Commit
`0ee13dc` (2026-10-16) replaced it with the watcher loop. The original reasoning was not
recorded; points marked (inferred) are reconstructed.

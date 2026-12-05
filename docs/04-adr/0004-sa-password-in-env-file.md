---
status: accepted
date: 2026-10-15
decision-makers: project maintainers
---

# Read the SA password from a local env file

## Context and Problem Statement

The SA password must stay out of git, but two Compose services and the health check all need
the same password. Where does the password come from?

## Decision Drivers

* The password must never be committed to git.
* Two services and the health check must share one value.
* Setup must work the same way on macOS, Windows and Linux.

## Considered Options

* Read `MSSQL_SA_PASSWORD` from a local env file that git ignores
* Write the password in `docker-compose.yml`
* Docker secrets

## Decision Outcome

Chosen option: "Read `MSSQL_SA_PASSWORD` from a local env file that git ignores", because it
keeps the password out of git and needs only one setup step on every operating system.

### Consequences

* Good, because the password stays out of git.
* Good, because Compose stops with an error that names the variable when it is not set.
* Bad, because the password is stored in plain text in a local file and in the container environment.
* Bad, because a weak password can be guessed by other devices on the same network (see [R2](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`.gitignore` lists `.env`. `.env.example` holds a placeholder. `docker-compose.yml` uses the
`${MSSQL_SA_PASSWORD:?...}` form, so Compose fails when the variable is not set. Compliance is
checked by reading these files. No automated test exists.

## Pros and Cons of the Options

### Write the password in `docker-compose.yml`

* Good, because there is no setup step.
* Bad, because the password is committed to git. This breaks the rule that the password is never committed.

### Docker secrets

* Good, because the password is not a plain environment variable.
* Bad, because each operating system needs extra setup (inferred reason for not using them here).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`.gitignore`, `.env.example`, `docker-compose.yml` (first added in commit `d00fa4b`,
2026-10-15). The original reasoning was not recorded; points marked (inferred) are
reconstructed.

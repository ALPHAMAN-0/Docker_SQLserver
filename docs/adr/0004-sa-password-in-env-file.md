# ADR-0004: Read the SA password from a local env file

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The SA password must not be in git. The README and `.gitignore` both say so. Two compose services and the healthcheck all need the same password.

## Decision

`docker-compose.yml` reads `MSSQL_SA_PASSWORD` from the environment. The value comes from a local env file that git ignores. Compose stops with an error if the variable is not set. Only `.env.example` with a placeholder value is committed.

## Alternatives Considered

### Alternative 1: Write the password in `docker-compose.yml`
- **Pros**: no setup step.
- **Cons**: the password is committed to git.
- **Why not**: it breaks the rule that the password is never committed.

### Alternative 2: Docker secrets
- **Pros**: the password is not a plain environment variable.
- **Cons**: extra setup on each OS.
- **Why not**: (inferred) the repo aims for a simple setup on three operating systems.

## Consequences

### Positive
- The password stays out of git.

### Negative
- The password is stored in plain text in a local file and in the container environment.

### Risks
- A weak password can be guessed by other devices on the same network. The README warns about this. See risk R2 in [the risks file](../architecture/11-risks-and-technical-debt.md).

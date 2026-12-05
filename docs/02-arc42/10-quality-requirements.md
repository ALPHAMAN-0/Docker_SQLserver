# 10. Quality requirements

This section gives the quality tree and the scenarios that test it. The requirement IDs link to the [RTM](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart LR
  Q["Quality"] --> U["Usability"]
  Q --> R["Reliability"]
  Q --> P["Portability"]
  Q --> S["Security"]
  U --> QS03["QS-03 save rebuilds"]
  U --> FR01["FR-01 one command starts"]
  R --> QS02["QS-02 restart keeps data"]
  R --> QS04["QS-04 failed run is reported"]
  P --> QS05["QS-05 Apple Silicon start"]
  S --> QS01["QS-01 password required"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Security | Source: developer. Stimulus: runs `docker compose up` without setting the password. Response: Compose stops with a message that names `MSSQL_SA_PASSWORD` | Target not defined; the message is in `docker-compose.yml` (`:?` error text) | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Reliability | Source: developer. Stimulus: restarts Docker with unchanged scripts. Response: no rebuild, data is kept | Target not defined; the check is the fingerprint in `sql-watch.sh` | FR-06 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-03 | Usability | Source: developer. Stimulus: saves a script file. Response: the rebuild starts | About 2 s (inferred from a 1 s poll and a 1 s settle delay in `sql-watch.sh`) | FR-05 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-04 | Reliability | Source: a script. Stimulus: contains an SQL error. Response: the log shows `=== FAILED`, and the next save or start rebuilds again | Target not defined | FR-10 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-05 | Portability | Source: developer on Apple Silicon. Stimulus: starts the server. Response: the container starts under Rosetta | Target not defined; not tested | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

No timing or load measurements exist in the repository. QS-03 is an estimate from the script.

**Evidence:** `docker-compose.yml`, `sql-watch.sh`, `README.md`

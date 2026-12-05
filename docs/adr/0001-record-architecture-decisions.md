# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown. The date above is the date this record was written, because no dated file in the repo shows an earlier one.

## Context

The repo holds the setup for a SQL Server that several .NET projects share. Choices such as the Docker image, the password handling and the rebuild rule shape everything that uses the databases. Today the reasons for them are only partly in the README and in comments inside the scripts.

## Decision

We record architecture decisions as ADRs in `docs/adr/`, in the Nygard format from adr.github.io.

## Alternatives Considered

### Alternative 1: Keep decisions in the README only
- **Pros**: one file to read.
- **Cons**: the README is written for setup. Reasons for choices get lost as it changes.
- **Why not**: (inferred) the README covers how to use the repo, not why it works this way.

### Alternative 2: Keep decisions in an external wiki
- **Pros**: easy to edit.
- **Cons**: not reviewed in pull requests, and it drifts from the code.
- **Why not**: (inferred) the repo's docs-as-code rule keeps docs next to the code.

## Consequences

### Positive
- Each decision has a reason and stays reviewable with the code.

### Negative
- One more set of files to keep up to date.

### Risks
- ADRs go stale if they are not updated. The rule in `docs/README.md` asks for a new ADR for each new decision.

# Docs for Docker_SQLserver

Last reviewed: 2026-12-05. These docs were reconstructed from the code, so each ADR says so in its Backfilled line.

## What is here

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture docs, sections 1 to 12 |
| [adr/](adr/README.md) | Architecture Decision Records, the index and a blank template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: requirement, design, code, tests, status |

The project overview and setup steps are in the repo [README](../README.md).

## Docs as code

- Docs live in this repo, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change to the code and its docs go in the same pull request.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with a new ADR and change the old status.
- Every new requirement gets a row in the traceability matrix.

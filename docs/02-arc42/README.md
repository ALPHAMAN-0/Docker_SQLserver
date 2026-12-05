# arc42: the architecture in 12 sections

This folder holds the arc42 architecture document for the shared SQL Server setup. The repository runs one SQL Server 2022 container for local .NET development, plus a Script Watcher container. The watcher rebuilds the `section_b` and `storeDb` databases from the `scripts/` folder each time a file there is saved. There is no application code in the repository.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Shared local SQL Server for .NET developers; setup in one command; four quality goals |
| 2 | [Architecture constraints](02-architecture-constraints.md) | amd64 image under Rosetta, Bash in the container, one fixed set of database names |
| 3 | [Context and scope](03-context-and-scope.md) | Developers, database tools, .NET applications and the Windows VM connect on port 1433 |
| 4 | [Solution strategy](04-solution-strategy.md) | Docker, rebuild from SQL files, password in a local env file, watcher as a second container |
| 5 | [Building block view](05-building-block-view.md) | Two Compose services, the watcher script with four functions, two SQL scripts |
| 6 | [Runtime view](06-runtime-view.md) | First start, saving a script, and an application connecting |
| 7 | [Deployment view](07-deployment-view.md) | Runs on a developer machine with Docker; port 1433 on all host addresses; environment variables |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | The `sa` login only, volume persistence, fingerprint rebuild, `tee` logging |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Six MADR records, from the Markdown ADR format to the port publishing |
| 10 | [Quality requirements](10-quality-requirements.md) | Usability, reliability, portability and security scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Eight risks, among them the rebuild that erases data, the open port and the root watcher |
| 12 | [Glossary](12-glossary.md) | Terms for SQL Server, Docker, the watcher and the docs |

## Quick tour

For a ten-minute overview, read:

1. [§1 Introduction and goals](01-introduction-and-goals.md)
2. [§3 Context and scope](03-context-and-scope.md), with the [C4 Level 1 diagram](../03-c4-model/01-system-context.md)
3. [§4 Solution strategy](04-solution-strategy.md)
4. [§5 Building block view](05-building-block-view.md), with the [C4 Level 2 diagram](../03-c4-model/02-container.md)

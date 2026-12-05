# C4 model: architecture diagrams

The [C4 model](https://c4model.com) shows the architecture as maps at different zoom levels.
Each level answers a different question, and the diagrams here are the single source that
[arc42](../02-arc42/README.md) links to.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The shared SQL Server as one box, its users and the external systems it talks to | Everyone |
| 2 | [02-container.md](02-container.md) | The containers, file stores and volume inside the system, and how they talk | Technical people |
| 3 | [03-component.md](03-component.md) | The parts inside the Script Watcher container | Developers |
| 4 | [04-code.md](04-code.md) | The one table the repository defines (`Products`) | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the containers run: developer machines, Docker, the Windows VM | Developers, operators |

In C4, a container is anything that runs or stores data separately. It is not the same as a
Docker container, although here most containers are Docker containers.

## Names used in these docs

Every page uses these names. Change a name here first, then everywhere else.

| Name | C4 type | Where it lives in the repository |
|------|---------|----------------------------------|
| Developer | Person | Not in the repository (a role) |
| Shared SQL Server | Software system | The whole Compose project `sqlserver` |
| SQL Server | Container | Service `sqlserver` in `docker-compose.yml` |
| Script Watcher | Container | Service `sqlserver-watch`, which runs `sql-watch.sh` |
| Scripts folder | Data store (local folder) | `scripts/` |
| Run log | Data store (file) | `scripts-run.log`, written at run time and gitignored |
| Database volume | Data store (Docker volume) | `mssql-data` |
| Watch Loop | Component | Main loop of `sql-watch.sh` |
| Fingerprint | Component | Functions `fingerprint` and `applied_fingerprint` in `sql-watch.sh` |
| Rebuild Runner | Component | Function `run_scripts` in `sql-watch.sh` |
| Run Logger | Component | Function `rebuild` in `sql-watch.sh` (writes through `tee`) |
| Database tools | External system | SSMS and DBeaver, named in `README.md` |
| .NET Applications | External system | Projects outside this repository (connection string in `README.md`) |
| Windows VM in UTM | External system | Windows guest in UTM, named in `README.md` |
| Microsoft Container Registry | External system | `mcr.microsoft.com`, the image source in `docker-compose.yml` |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. **Every element** shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. **Every arrow** points one way and has a label: a verb phrase plus the protocol or technology.
3. **Every diagram** has a heading that says its level and scope.
4. **At most about 15 to 20 elements** per diagram.
5. **Same names everywhere**, as listed above.
6. **Only what exists.** Every element and arrow is backed by a file in the repository or by
   the README. Platform behaviour that the code relies on is marked `(inferred)`.

**Evidence:** `docker-compose.yml`, `sql-watch.sh`, `README.md`, `scripts/01_section_b.sql`, `scripts/02_storeDb.sql`

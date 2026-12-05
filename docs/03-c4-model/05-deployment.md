# C4 Deployment: where the containers run

This supplementary diagram shows where the containers run. The only deployment target in the
repository is a developer machine with Docker Desktop (macOS, Windows with WSL 2) or Docker
Engine (Linux). No production hosting is defined. It is for developers and operators.

```mermaid
flowchart TB
    subgraph registry ["Microsoft Container Registry [Deployment node: image registry]"]
        image["<b>SQL Server image</b><br/>[Container image: mssql/server 2022-latest]"]
    end
    subgraph host ["Developer machine [Deployment node: macOS, Windows with WSL 2, or Linux]"]
        subgraph docker ["Docker Desktop or Docker Engine [Deployment node: container runtime]"]
            sqlI["<b>SQL Server</b><br/>[Container: SQL Server 2022 Developer, linux/amd64]"]
            watchI["<b>Script Watcher</b><br/>[Container: Bash script]"]
            volI[("<b>Database volume</b><br/>[Container: mssql-data]")]
        end
        folderI[("<b>Scripts folder and run log</b><br/>[Container: repository folder]")]
    end
    subgraph vm ["Windows VM in UTM [Deployment node: UTM virtual machine]"]
        vmI["<b>Database tools and .NET Applications</b><br/>[Deployment node: Windows guest]"]
    end

    image -->|"Supplies the image to<br/>[Docker pull over HTTPS]"| sqlI
    watchI -->|"Runs sqlcmd against<br/>[TDS on port 1433, Compose network]"| sqlI
    sqlI -->|"Stores database files in<br/>[Docker volume]"| volI
    watchI -->|"Reads scripts and writes the log through<br/>[bind mount at /work]"| folderI
    vmI -->|"Connects to the Mac at 192.168.64.1<br/>[TDS on port 1433]"| sqlI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class sqlI,watchI,volI,folderI,image c4container
    style registry fill:none,stroke:#444444
    style host fill:none,stroke:#444444
    style docker fill:none,stroke:#444444,stroke-dasharray:5 5
    style vm fill:none,stroke:#444444
```

Legend: the blue boxes are containers, the boxes with a border are deployment nodes.

## Deployment nodes

| Node | Type | Runs | Notes |
|------|------|------|-------|
| Microsoft Container Registry | Image registry | The `mssql/server:2022-latest` image | Tag is not pinned (see [R6](../02-arc42/11-risks-and-technical-debt.md)) |
| Developer machine | Host computer | Docker Desktop or Docker Engine | Port 1433 is published on all host addresses ([ADR-0006](../04-adr/0006-publish-port-1433-on-all-host-addresses.md)) |
| Windows VM in UTM | Virtual machine | Database tools and .NET Applications, connecting to the Mac | Uses UTM Shared Network, gateway `192.168.64.1` (README) |

If the repository is run on a machine other than a developer's, it is not documented. Production
hosting is unknown.

**Evidence:** `docker-compose.yml`, `README.md`, `.env.example`

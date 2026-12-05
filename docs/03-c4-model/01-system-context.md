# C4 Level 1: System context, Shared SQL Server

This diagram shows the shared SQL Server as one box, the developer who runs it, and the
external systems that connect to it. It is for everyone.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]<br/>Starts the server and edits the SQL scripts"])
    sys["<b>Shared SQL Server</b><br/>[Software System]<br/>Gives local .NET projects one SQL Server with sample databases"]
    tools["<b>Database tools</b><br/>[External System]<br/>SSMS and DBeaver, used to query the databases"]
    apps["<b>.NET Applications</b><br/>[External System]<br/>ASP.NET Core and EF Core projects that use the databases"]
    vm["<b>Windows VM in UTM</b><br/>[External System]<br/>Windows guest that runs Visual Studio and SSMS"]
    registry["<b>Microsoft Container Registry</b><br/>[External System]<br/>Supplies the SQL Server 2022 image"]

    dev -->|"Starts the server and saves SQL files using<br/>[Docker Compose, local files]"| sys
    tools -->|"Queries databases using<br/>[TDS on port 1433]"| sys
    apps -->|"Reads and writes rows using<br/>[TDS on port 1433]"| sys
    vm -->|"Connects through 192.168.64.1<br/>[TDS on port 1433]"| sys
    sys -->|"Pulls the SQL Server image using<br/>[HTTPS]"| registry

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev c4person
    class sys c4system
    class tools,apps,vm,registry c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer | Person | Not applicable | Starts the server with Docker Compose and saves the SQL files that define the databases |
| Shared SQL Server | Software system | Docker Compose project `sqlserver` | Runs SQL Server 2022 and rebuilds its sample databases from `scripts/` |
| Database tools | External system | SSMS, DBeaver | Query and inspect the databases |
| .NET Applications | External system | ASP.NET Core, EF Core | Read and write the databases through a connection string (the code is not in this repository) |
| Windows VM in UTM | External system | Windows in UTM, Shared Network | Connects to the Mac's address `192.168.64.1` |
| Microsoft Container Registry | External system | `mcr.microsoft.com` | Hosts the `mssql/server:2022-latest` image |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | Shared SQL Server | Starts the server and saves SQL files | Docker Compose CLI, local files |
| Database tools | Shared SQL Server | Queries the databases | TDS on port 1433 |
| .NET Applications | Shared SQL Server | Reads and writes rows | TDS on port 1433 |
| Windows VM in UTM | Shared SQL Server | Queries the databases | TDS on port 1433 through `192.168.64.1` |
| Shared SQL Server | Microsoft Container Registry | Pulls the image | HTTPS (Docker pull) |

**Evidence:** `docker-compose.yml`, `README.md`, `.env.example`

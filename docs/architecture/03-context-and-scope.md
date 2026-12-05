# 3. Context and scope

## Business context

Developers write .NET applications on a Mac, Windows PC or Linux machine. Each needs a SQL Server to test against. This repo gives them one local server, with a few sample databases and tables, that they can share across projects.

## Technical context

The system boundary is the Docker Compose project `sqlserver`. Outside it sit the Docker Desktop host, the developer's editor, and the clients that connect on port 1433.

```mermaid
flowchart LR
  dev["Developer editing scripts"] -->|"saves .sql file"| scripts["scripts folder in repo"]
  dev -->|"SSMS or DBeaver on port 1433"| sql
  dotnet[".NET app on the host"] -->|"connection string on port 1433"| sql
  vm["Windows VM in UTM"] -->|"port 1433 via 192.168.64.1"| sql
  subgraph box["Docker Compose project sqlserver"]
    sql["sqlserver container"]
    watch["sqlserver-watch container"]
  end
  scripts -->|"polled every second"| watch
  watch -->|"sqlcmd over the compose network"| sql
  watch -->|"writes output"| log["scripts-run.log in repo folder"]
```

| Channel | Partner | Protocol and port |
|---------|---------|-------------------|
| Developer tools | SSMS, DBeaver | TDS on 1433 (SQL Server login `sa`) |
| .NET apps | ASP.NET Core and EF Core projects | TDS on 1433 (connection string from the README) |
| Windows VM | UTM Shared Network, gateway `192.168.64.1` (README) | TDS on 1433 |
| File system | The repo folder, mounted at /work in the watcher | File read and write |

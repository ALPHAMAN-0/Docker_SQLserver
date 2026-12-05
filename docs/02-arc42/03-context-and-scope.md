# 3. Context and scope

This section says who uses the server, which systems talk to it and where the system's boundary is.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Developer | SQL scripts saved in `scripts/`, and `docker compose` commands | Databases that match the scripts, and the run log |
| Database tools (SSMS, DBeaver) | SQL queries | Result sets |
| .NET Applications (separate projects) | Reads and writes through EF Core | Rows and errors |
| Windows VM in UTM | Queries through the Mac's gateway address | Result sets |

Developers write .NET applications on a Mac, Windows PC or Linux machine. Each one needs a SQL Server to test against. This repository gives them one local server, with two databases (`section_b`, which starts empty, and `storeDb`, which has sample rows), that they can share across projects.

## Technical context

The system boundary is the Docker Compose project `sqlserver`. The C4 pages give the full picture:
[C4 Level 1: System Context](../03-c4-model/01-system-context.md) and
[C4 Level 2: Container](../03-c4-model/02-container.md).

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Developer tools | TDS on port 1433, SQL Server login `sa` | Published port `1433` on the host |
| .NET applications | TDS on port 1433, connection string from `README.md` (`DefaultConnection`) | Published port `1433` on the host |
| Windows VM in UTM | TDS on port 1433 through `192.168.64.1` (UTM Shared Network gateway) | Published port `1433` on the host |
| Script files | SQL text, read every second | Bind mount of the repository folder at `/work` |
| Run log | Plain text, `scripts-run.log` | Written through `tee` to the repository folder |
| Registry | Container image `mcr.microsoft.com/mssql/server:2022-latest` | Docker pull |

**Scope.** Inside the system: the two Compose services, the watcher script, the two SQL scripts, the
volume and the run log. Outside it: the applications that use the databases (not in this
repository), the database tools, Docker Desktop itself, and the Microsoft image registry.

**Evidence:** `docker-compose.yml`, `sql-watch.sh`, `README.md`, `scripts/02_storeDb.sql`

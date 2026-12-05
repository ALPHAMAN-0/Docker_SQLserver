---
status: accepted
date: 2026-10-16
decision-makers: project maintainers
---

# Publish SQL Server port 1433 on all host addresses

## Context and Problem Statement

A Windows virtual machine in UTM must reach the SQL Server running on the Mac. The first
version of the compose file published the port on `127.0.0.1` only, so only the Mac could
connect. Should the port be reachable from other addresses on the host?

## Decision Drivers

* The Windows VM in UTM must connect to the server at the host gateway address.
* Local tools on the Mac must keep working.
* Exposure to the local network must stay as small as the setup needs.

## Considered Options

* Publish `1433:1433`, so the port is reachable on all host addresses
* Bind to `127.0.0.1` only (the first version)
* Bind only to the UTM gateway address (inferred, not tried in the repository)

## Decision Outcome

Chosen option: "Publish `1433:1433`, so the port is reachable on all host addresses", because
it lets the Windows VM in UTM connect at `192.168.64.1` with no extra network setup. The
trade-off is that other devices on the same network can also reach the port.

### Consequences

* Good, because the Windows VM in UTM and other local tools can connect.
* Good, because the README gives one connection string for every client.
* Bad, because anyone on the same network can try to log in with the `sa` login (see [R2](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`docker-compose.yml` has `"1433:1433"` under `ports`, with a comment that names the UTM address.
The README asks for a strong SA password. Compliance is checked by reading the compose file.
No automated test exists.

## Pros and Cons of the Options

### Bind to `127.0.0.1` only

* Good, because only the Mac can connect.
* Bad, because the Windows VM in UTM cannot connect.

### Bind only to the UTM gateway address

* Good, because only the VM network can reach the port (inferred).
* Bad, because it depends on the UTM network mode and address, which differ between machines (inferred).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `docker-compose.yml` (the first commit
`d00fa4b`, 2026-10-15, published `127.0.0.1:1433:1433`; commit `0ee13dc`, 2026-10-16,
published `1433:1433`), `README.md` section "Windows VM in UTM". The original reasoning was
not recorded; points marked (inferred) are reconstructed.

# Secure hybrid-cloud connectivity lab

I built this lab to connect an Ubuntu VM on my laptop to a private PostgreSQL database on AWS, through a WireGuard site-to-site tunnel that I set up and route myself. The database never gets a public IP, so the tunnel is the only way in.

**Status:** The tunnel, database access, access limits and restart recovery all work, and the tests below show it. This is a student lab I built to learn, not a production deployment or a formal audit.

## Architecture

Open the [editable diagrams.net topology](diagrams/hybrid-cloud-topology.drawio) using [diagrams.net](https://app.diagrams.net/) (File → Open from → Device). The diagram was created using the diagrams.net web editor.

```mermaid
flowchart LR
  subgraph LAN["On-premises • VirtualBox"]
    A["Application VM<br/>10.10.0.10"]
    G["Linux gateway<br/>LAN 10.10.0.1<br/>wg0 10.255.0.2"]
    A <-->|"LAN"| G
  end
  subgraph VPC["AWS VPC • 10.20.0.0/16"]
    subgraph PUBLIC["Public subnet"]
      W["EC2 WireGuard gateway<br/>10.20.1.10<br/>wg0 10.255.0.1"]
    end
    subgraph PRIVATE["Private subnet • 10.20.2.0/24"]
      D[("PostgreSQL 16<br/>10.20.2.10<br/>No public IP")]
    end
    W <-->|"TCP 5432 / ICMP"| D
  end
  G <-->|"WireGuard • UDP 51820"| W
  A -.->|"Verified PostgreSQL TLS 1.3"| D
```

| Component | Address / role |
|---|---|
| On-prem application | 10.10.0.10/24; Ubuntu; PostgreSQL client |
| On-prem gateway | 10.10.0.1/24 LAN; VirtualBox NAT WAN; 10.255.0.2/30 tunnel |
| AWS gateway | 10.20.1.10; 10.255.0.1/30 tunnel; Elastic IP (omitted) |
| AWS database | 10.20.2.10; private subnet; PostgreSQL 16; encrypted EBS |
| AWS return route | 10.10.0.0/24 via WireGuard gateway |
| Database | hybrid_lab; app.events |
| Application role | hybrid_app; SELECT and INSERT only on app.events |

Traffic from the application crosses the on-prem gateway and encrypted WireGuard tunnel, then enters the database subnet through the AWS gateway. The original application source address is preserved (no SNAT on this database path). The AWS return route directs replies back through the gateway. IP forwarding is enabled on both gateways; EC2 source/destination checking is disabled on the routing appliance. Stateful forwarding rules restrict PostgreSQL access to the application host.

## Security design

- No public IPv4 address on the database EC2 instance; private listening address plus loopback.
- Security groups and Linux stateful forwarding rules constrain the database path to TCP 5432 from the authorized application host; scoped ICMP for diagnostics.
- Gateway forward chains default to DROP with explicit permitted flows.
- PostgreSQL host-based access rule requires TLS and SCRAM-SHA-256 for the app role and source IP.
- A dedicated self-signed server certificate with an IP SAN is trusted by the application; SHA-256 fingerprint checked through an authenticated admin path.
- Client connection requires `sslmode=verify-full` and `channel_binding=require`; observed TLS 1.3 with TLS_AES_256_GCM_SHA384.
- App role can insert and read event records but cannot update or delete them.

## Validation evidence

| Test | Observed result |
|---|---|
| Initial LAN-to-AWS ICMP test | 30/30 replies, 0% loss, 27.151 ms average RTT |
| Repeated TCP 5432 probes | 10/10 successful |
| Verified TLS connection | TLS 1.3, certificate verification and channel binding required; client observed as 10.10.0.10 |
| SQL INSERT and SELECT | Success; same record retrieved |
| SQL UPDATE and DELETE | Permission denied (non-destructive WHERE FALSE) |
| Non-encrypted database session | Rejected: no matching pg_hba.conf entry |
| Gateway-originated DB probe | Timed out as expected for an unauthorized source; not proof of every possible denied path |
| AWS restart | PostgreSQL online; gateway forwarding and persistent firewall active; original row retained |
| End-to-end after VM restarts | 4/4 replies, 0% loss, 26.554 ms average RTT; TCP 5432 and verified TLS SELECT succeeded |

One early database connection timed out. I retried it, and every test after that passed. These results show the lab working when I tested it, not an uptime promise.

## Documentation

- [Security review and remaining hardening](docs/security-review.md)
- [Troubleshooting case studies](docs/troubleshooting.md)
- [Operations and restart runbook](docs/operations-runbook.md)
- [Validation evidence and SQL examples](docs/validation.md)

## Scope and next steps

Right now the application is a PostgreSQL client and a sample event table, not a deployed web service. I set everything up by hand, so there's no Terraform or CI/CD here yet. Next, I'd like to add infrastructure as code, a backup and restore drill, certificate rotation, monitoring and alerting, and a second gateway. I left out public addresses, credentials, keys and AWS resource IDs on purpose.

## References

- [AWS VPC example routing options](https://docs.aws.amazon.com/vpc/latest/userguide/route-table-options.html)
- [PostgreSQL 16 TLS client verification](https://www.postgresql.org/docs/16/libpq-ssl.html)
- [PostgreSQL 16 preventing server spoofing](https://www.postgresql.org/docs/16/preventing-server-spoofing.html)

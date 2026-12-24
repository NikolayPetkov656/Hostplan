# Hosting design

**Three hosts, one private network, no Kubernetes.** Only the website is public.

```mermaid
flowchart LR
    users([Users]) -->|443| web
    admin([Admin]) -->|VPN| obs
    subgraph private network
        scraper[scraper] -->|5432, staging only| web[web + Postgres]
        web -->|telemetry| obs[observability]
        scraper -->|telemetry| obs
    end
    scraper --> sites([Target sites])
```

## Why split

| | |
|---|---|
| **Blast radius** | A full disk or bad upgrade hits one role |
| **Resources** | Scraper RAM and log disk can't starve the DB |
| **Security** | The scraper handles untrusted content, so it lives away from DB files and secrets |
| **Networking** | Scraper IP bans don't touch the site |
| **Deploys** | Ship the scraper without risking the site |
| **Failure isolation** | Logs survive the crash they explain |
| **Cost** | About €78/mo, versus €30 for one 4 vCPU / 8 GB host |

One server is fine for a prototype. With budget for two, move the scraper out first.

## Hosts

| Host | Size | Inbound |
|---|---|---|
| web + Postgres | 4 vCPU / 8 GB | 80/443 public, 5432 from scraper |
| scraper | 2 vCPU / 4 GB | none |
| observability | 4 vCPU / 8 GB | telemetry from hosts, Grafana over VPN |

SSH over VPN only. Sizes are starting points.

## Rules

1. Postgres and Grafana never bind to `0.0.0.0`.
2. Every host runs its own firewall. Hetzner's doesn't filter private traffic.
3. Internal traffic uses TLS. Hetzner's private network isn't encrypted.
4. The scraper writes to staging tables only. The app validates and promotes.
5. Hosts push telemetry. Observability holds no keys to them.
6. DB backups go to object storage, and restores get tested.
7. An external uptime check watches the site.

## On AWS

| Hetzner | AWS |
|---|---|
| Private network | VPC, private subnets |
| Firewalls | Security groups |
| Postgres on host | RDS |
| VPN | SSM or VPN |
| Object storage | S3 |

## Known limit

This is isolation, not high availability. If the web host dies, the site is down until restored. Next step: Postgres on its own host, then a replica.

<sub>Hetzner CPX list prices, Helsinki, excl. VAT, 2026-12-24. Backup storage is extra.</sub>

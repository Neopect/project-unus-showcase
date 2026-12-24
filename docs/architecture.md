# Architecture

[Back to the overview](../README.md)

## Two servers, two jobs

I run two Proxmox servers and gave each one a clear role. `svpve1` runs services and `svpve2` runs storage. They aren't clustered. I can take the storage server down to work on a disk and still have DNS and remote access, because those live on the other box.

The tradeoff is that there's no failover. If `svpve1` dies, the services on it are down until I fix or rebuild it. The full reasoning is in [decision 0001](decisions/0001-two-node-split.md).

| VM | Host | Job |
| --- | --- | --- |
| SVNET01 | svpve1 | Infrastructure: DNS and remote access |
| SVAPP01 | svpve1 | Apps, all behind one reverse proxy |
| SVNAS01 | svpve2 | File storage |

All three VMs run Debian 13. Names follow one pattern, `sv<role><number>`, so I can tell what a machine does from its name.

## Network

Everything is on one subnet, `192.168.8.0/24`. The addresses are grouped by purpose so there's a plan to follow whenever I add something:

| Range | Use |
| --- | --- |
| `.1` | Router |
| `.2 – .9` | Network appliances |
| `.10 – .19` | Hypervisors |
| `.20 – .49` | Infrastructure VMs |
| `.50 – .99` | Application VMs |
| `.100 – .199` | DHCP clients |
| `.200 – .254` | Reserved |

| Address | Host |
| --- | --- |
| `192.168.8.1` | Router |
| `192.168.8.10` | svpve1 |
| `192.168.8.11` | svpve2 |
| `192.168.8.21` | SVNET01 |
| `192.168.8.22` | SVNAS01 |
| `192.168.8.51` | SVAPP01 |

The grouping is only organization. It isn't security, because nothing stops one group from talking to another. Fixing that is at the top of [what's next](whats-next.md).

## DNS

The router points clients at Pi-hole, which does two things: it blocks ads and trackers, and it holds the local records. Lab machines use the `home.arpa` domain, such as `svapp01.home.arpa`. I picked it because it's [reserved for home networks](decisions/0002-home-arpa.md).

## HTTPS and web apps

```mermaid
flowchart LR
    C[Client] -- "1. where is links.example.com?" --> P[Pi-hole]
    P -- "2. SVAPP01" --> C
    C -- "3. HTTPS" --> CA[Caddy]
    subgraph SVAPP01
        CA -- proxy network --> V[Vaultwarden]
        CA -- proxy network --> A[Actual Budget]
        CA -- proxy network --> L[Linkwarden]
        L -- link-backend network --> D[(Postgres)]
        L -- link-backend network --> M[(Meilisearch)]
    end
```

Caddy is the only container on SVAPP01 with ports open to the network. The apps sit on a shared Docker network called `proxy`, and Caddy reaches them by container name. None of them publish their own ports, so there's no unencrypted way around the front door.

Caddy gets its certificates through a Cloudflare DNS challenge. That proves I own the domain without opening an inbound port for the certificate check.

Linkwarden also needs a database and a search engine. Those are on a separate internal network that Caddy, the other apps and the internet can't reach. I landed on that design after [troubleshooting a 502](troubleshooting/linkwarden-502.md).

## Remote access

SVNET01 runs Tailscale as a subnet router. My phone and laptop can reach the lab from anywhere at the same addresses I use at home, and their DNS goes through Pi-hole too, so ad blocking follows me onto cellular.

It isn't set up as an exit node. DNS and lab traffic go home, and everything else goes straight to the internet.

## Storage

`svpve2` has two 2 TB drives in a ZFS mirror named `STPL01`, with `lz4` compression. SVNAS01 uses a virtual disk on that pool, and OpenMediaVault shares folders from it over NFS and SMB.

A mirror survives one failed drive. It isn't a backup. It won't help with a deleted file, a bad update or a dead server.

App data stays on local disk on SVAPP01 instead of the NAS, so restarting the NAS doesn't pull a database out from under a running app.

## Documentation

I keep the lab's working notes in an Obsidian vault with templates for hardware, hosts, services and runbooks. This repo is the cleaned-up public version. Credentials live in Vaultwarden.

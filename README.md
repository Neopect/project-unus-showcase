# Project Unus

Project Unus is my home lab. It runs services I use every day, and it's where I practice networking, virtualization and Linux administration on real hardware. When something breaks, I'm the one who has to figure out why, and then I write it down.

This repo is a snapshot of the lab as it stands in December 2026: what I built, why I built it that way, what went wrong, and what I still need to fix.

## About me

I'm Tyler Moen, an IT Analyst with a background in end-user support, device deployment and documentation. I have a degree in Cyber Defense from Hennepin Technical College and the ISC2 CC certification and now Network+. I came to IT from hospitality, so I care about connecting with the people I work with and support regularly.

[Website](https://tylermoen.com) · [GitHub](https://github.com/Neopect) · [LinkedIn](https://www.linkedin.com/in/tylerm-moen/)

## The lab at a glance

```mermaid
flowchart TB
    NET((Internet)) --> RTR["GL.iNet Slate 7<br/>router · 192.168.8.1"]
    RTR --> SW["Netgear GS308E<br/>8-port smart switch"]
    SW --> PVE1
    SW --> PVE2

    subgraph PVE1["svpve1 · Beelink SER5 · Proxmox VE"]
        NET01["SVNET01<br/>Pi-hole DNS<br/>Tailscale subnet router"]
        APP01["SVAPP01<br/>Caddy reverse proxy<br/>Vaultwarden · Actual Budget · Linkwarden"]
    end

    subgraph PVE2["svpve2 · UGREEN DXP2800 · Proxmox VE"]
        NAS01["SVNAS01<br/>OpenMediaVault"]
        POOL[("STPL01<br/>ZFS mirror · 2 × 2 TB")]
        NAS01 --- POOL
    end

    APP01 -. NFS .-> NAS01
```

| Hardware | Role | Specs |
| --- | --- | --- |
| Beelink SER5 | Compute and services | Ryzen 7 5700U (8C/16T), 32 GB RAM, 500 GB NVMe |
| UGREEN DXP2800 | Storage | Intel N100, 8 GB RAM, 2 × 2 TB WD Red |
| GL.iNet Slate 7 | Router and gateway | Wi-Fi off, lab LAN is wired only |
| Netgear GS308E | Switch | 8 × 1 GbE, VLAN capable (not configured yet) |

| Service | What it does for me | Runs on |
| --- | --- | --- |
| Pi-hole | DNS for the whole network, local records and ad blocking | SVNET01, Docker |
| Tailscale | Remote access to the lab | SVNET01, native |
| Caddy | HTTPS and reverse proxy for every web app | SVAPP01, Docker |
| Vaultwarden | Password manager, including the lab's own credentials | SVAPP01, Docker |
| Actual Budget | Budgeting | SVAPP01, Docker |
| Linkwarden | Bookmarks and page archiving | SVAPP01, Docker |
| OpenMediaVault | NFS and SMB file shares | SVNAS01, on Debian |

## Where to start

If you only read a few pages, I'd pick these:

1. **[Linkwarden 502 behind Caddy](docs/troubleshooting/linkwarden-502.md)**: a 502 error that taught me how Docker networks really work.
2. **[Mounting a NAS share over NFS](docs/troubleshooting/nfs-mount.md)**: a misleading error message, and how I ruled things out until I found the cause.
3. **[Running Tailscale natively](docs/decisions/0004-tailscale-native.md)**: why this one service isn't in Docker.
4. **[Current limits and what's next](docs/whats-next.md)**: what's weak today and where I'm taking it.

## Everything else

- **[Architecture](docs/architecture.md)**: how the network, DNS, HTTPS, remote access and storage fit together
- **[Decisions](docs/decisions/README.md)**: the options I weighed and why I chose what I did
- **[Troubleshooting](docs/troubleshooting/README.md)**: problems, dead ends and fixes
- **[Runbooks](docs/runbooks/README.md)**: steps I follow to build and rebuild things
- **[Configs](configs/README.md)**: the Docker Compose and Caddy files

Real service addresses are replaced with `example.com`, and secrets, usernames and hardware addresses are left out.

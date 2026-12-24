# 0004: Run Tailscale natively, not in Docker

**Status:** in place · **Decided:** October 2026 · [All decisions](README.md)

## Context

I wanted remote access to the whole lab, including file shares and Pi-hole's DNS filtering, not only the web apps. In Tailscale that means a subnet router, a machine that passes traffic to the rest of the LAN.

Nearly everything else I run is in Docker Compose, so Docker was the default choice.

## Options

- **Docker.** Matches my other services and keeps the config in a file. But a subnet router needs host networking, the TUN device, extra network privileges and a kernel setting on the host. That leaves little isolation, and remote access would depend on Docker running.
- **Native install.** Updates come with my normal `apt` updates, and it runs as its own service. It doesn't match how I run everything else, and the config is spread across a command, a web console and one system file.
- **On the router.** I considered it, but it gave me limited control and an older Tailscale version tied to the router's firmware.

## Decision

Native, on SVNET01. With that much host access, running it in Docker didn't add much.

The same method will work on a Proxmox host, where I don't want Docker installed. That's where I plan to put a second way in.

## Consequences

- The setup is documented as a [runbook](../runbooks/tailscale-subnet-router.md) instead of a Compose file.
- Tailscale's state folder holds the machine's private key, so it never gets copied or committed.
- Network services that need host access can be installed natively. Apps stay in Compose.
- SVNET01 is a single point of failure for remote access and for DNS on my remote devices. If it goes down while I'm away, I have to turn Tailscale off on my phone to get DNS back.

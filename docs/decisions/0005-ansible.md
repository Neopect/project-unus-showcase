# 0005: Use Ansible for deployments and patching

**Status:** accepted, **not built yet** · **Decided:** November 2026 · [All decisions](README.md)

## Context

I write configs on my PC and deploy them to the VMs. When I'm troubleshooting, I end up making changes in both places and they drift apart. This already caused confusion when I was [fixing Linkwarden](../troubleshooting/linkwarden-502.md). The VMs and Proxmox hosts also need regular patching, with more control than a blind scheduled job.

I want to:

- edit in one place, deploy with one command and keep the history in Git
- patch VMs and Proxmox hosts in a controlled order
- keep secrets in version control without storing them in plain text

## Options

- **Git, with a manual pull on each VM.** Simple, but it doesn't handle patching or secrets.
- **My own scripts.** Full control, but I'd be rebuilding what Ansible already does.
- **GitOps tools for Docker.** Good for containers, but they don't patch operating systems, and they're another service to run.
- **Ansible.** One tool and one inventory for deployments, patching and encrypted secrets. It works over SSH with no agent to install.

## Decision

Ansible, run from a small control VM on `svpve2`. I'll write and test on my PC, and the control VM will run the deployments. Putting it on the storage server keeps it separate from the critical VMs on `svpve1`, so patching that host doesn't take down the machine running the patch.

I also considered a rented cloud server. It would only reach the lab through SVNET01, so it would lose its connection whenever SVNET01 restarted. It would also mean keeping keys to every machine on a public server.

## Patch order

1. **SVAPP01:** apps are down briefly.
2. **SVNAS01:** storage is down briefly.
3. **SVNET01:** DNS and remote access go down. It's late in the order because everything before it needs DNS to download updates.
4. **The control VM:** last.

The Proxmox hosts get patched separately and less often, because restarting one takes its VMs with it.

## Consequences

- Changes have to be made in Git and deployed from there, not edited on the server.
- The control VM is another machine to build and maintain.
- DNS will be down briefly while SVNET01 restarts. A second Pi-hole would help with that later, as long as both have the same records.
- The password for the encrypted secrets has to be stored outside the lab, so I can still get to it if the lab is down.

## Still to test

- Whether Caddy really needs to start after the apps, or only needs the shared network to exist
- What happens to a running app's NFS mount when the NAS restarts
- Proxmox startup order, so DNS comes up before the apps

The first playbook will deploy one low-risk service from start to finish.

# Current limits and what's next

[Back to the overview](../README.md)

The lab works, and I rely on it. It's also built like a home network. My next version should look and behave more like one a business would run: segmented, redundant, secured on purpose and managed in a repeatable way.

**Nothing in the "plan" columns below is built yet.**

## Security

| Today | Plan |
| --- | --- |
| One flat network. Any device can try to reach any other. | Separate VLANs with firewall rules between them |
| Management pages share a network with everything else | A management network reachable only from an admin machine |
| SSH uses passwords | SSH keys, `sudo` per user, and no root login |
| Any device on my Tailscale network can reach the whole LAN | Access rules based on device and purpose |
| Accounts are created separately on each system | Central identity. I'm looking at Samba as a domain controller. |

My first draft of the segmentation:

| Network | What goes there | Intent |
| --- | --- | --- |
| Management | Proxmox, switch, router and NAS admin pages | Only reachable from an admin workstation |
| Trusted services | Password manager, budget, bookmarks | Reachable by my own devices |
| Media and general apps | Lower-risk apps | Can reach file shares, not management |
| Lab | Test VMs, domain controller experiments | Can't start connections to trusted services |
| Infrastructure | DNS, monitoring, backup | Provides services to the other networks |
| IoT | Smart home devices | Internet only |

The switch supports VLANs, but I still need to design the routing and firewall side before I turn them on.

## Redundancy

| Today | Plan |
| --- | --- |
| One Pi-hole. If SVNET01 goes down, so does DNS. | A second, synced DNS server on the other host |
| One way in remotely, through that same VM | A second Tailscale node on `svpve2` |
| If a Proxmox server fails, its VMs stay down | Work out what really needs failover, then design for it |
| No documented backup routine | Scheduled backups to separate storage, an off-site copy, and restore tests |

Backups come first here. The drive mirror covers one failure, and I store passwords and financial data on this lab.

## Operations

| Today | Plan |
| --- | --- |
| Configs are edited in two places and drift apart | Git as the source, deployed with [Ansible](decisions/0005-ansible.md) |
| Updates are run by hand | Patching in a set order, so DNS doesn't go down while another machine needs it |
| Several containers use the `latest` tag | Pinned versions and deliberate upgrades |
| I find out something is down when I try to use it | Monitoring, central logs and alerts |

## Order of work

1. Back up what matters, and prove I can restore it.
2. Move to SSH keys, then get the first service deployed through Ansible.
3. Design the VLANs and firewall rules on paper, then build them one network at a time.
4. Add the second DNS server and the second remote access path.
5. Add monitoring, then central identity.

I put backups and repeatable configs ahead of the network redesign because that's the change most likely to lock me out of something.


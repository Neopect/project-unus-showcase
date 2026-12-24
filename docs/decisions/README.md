# Decisions

[Back to the overview](../../README.md)

When a choice affects how the rest of the lab gets built, I write down the options, what I picked and why.

| # | Decision | Status |
| --- | --- | --- |
| 0001 | [Split the two servers by role](0001-two-node-split.md) | In place |
| 0002 | [Use `home.arpa` for lab names](0002-home-arpa.md) | In place |
| 0003 | [Use Pi-hole for DNS](0003-pi-hole-dns.md) | In place |
| 0004 | [Run Tailscale natively, not in Docker](0004-tailscale-native.md) | In place |
| 0005 | [Use Ansible for deployments and patching](0005-ansible.md) | Accepted, not built yet |

## Retired: Calibre-Web

I set up Calibre-Web for my ebooks with the library on the NAS. Later I found too many issues with maintaining the database and library while accessing across devices. I found that Calibre's documentation warns against keeping a library on a network drive anyways after testing it regardless. The app wasn't giving me enough to justify working around that, so I retired it. I did get a working NFS mount and [two](../troubleshooting/nfs-mount.md) [write-ups](../troubleshooting/nfs-fstab.md) out of it.

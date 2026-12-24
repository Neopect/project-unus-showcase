# 0001: Split the two servers by role

**Status:** in place · **Decided:** May 2026 · [All decisions](README.md)

## Context

I had a Beelink mini PC and a UGREEN NAS, and both can run Proxmox. I needed to decide how to divide the work.

- This is consumer hardware, with no remote management cards and no shared storage.
- I run it alone, and I want to take one server down without losing the whole lab.
- I wanted a real ZFS pool on physical disks. The NAS has the drive bays for that and the mini PC doesn't.

## Options

- **One server for everything.** Simplest, but it's a single point of failure and leaves hardware sitting unused.
- **A two-server cluster.** Closest to a business setup. It also adds a lot of moving parts on consumer hardware without shared storage, which is more than I wanted to troubleshoot in a learning lab.
- **Two standalone servers, split by role.** One runs services and the other runs storage.

## Decision

Split by role. `svpve1` runs services and `svpve2` runs storage.

## Consequences

- **Easier:** it's clear which server a new VM belongs on, and I can do maintenance on one server at a time.
- **Harder:** no live migration and no failover.
- **Risk:** DNS, remote access and the apps all sit on `svpve1`. If that hardware fails, they're down until I rebuild it, so I need backups stored somewhere else.

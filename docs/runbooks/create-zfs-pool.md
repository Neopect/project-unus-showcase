# Create a ZFS pool on Proxmox

How I made the two-disk mirror on `svpve2`. [All runbooks](README.md)

> **This erases the disks you select.** Check the serial numbers first.

## Before you start

- Empty disks installed in the node
- A pool name that follows `STPL<number>`
- A layout. With two disks, I use a mirror.

## Steps

1. In the Proxmox web page, go to the node's **Disks** page, select each disk and choose **Wipe Disk**. If that's greyed out, the disk is in use. Find out why before forcing anything.
2. If Proxmox doesn't offer the disks in the next step, choose **Initialize Disk with GPT**.
3. Go to **Disks → ZFS → Create: ZFS** and set:

   | Setting | Value |
   | --- | --- |
   | Name | `STPL01` |
   | RAID level | Mirror |
   | Compression | `lz4` |
   | ashift | `12`, for disks with 4K sectors |
   | Add storage | On |

## Check that it worked

- `zpool status STPL01` shows the pool and both disks as `ONLINE`.
- `zpool list` shows the size you expect.
- The pool shows up as a place to put VM disks.

## Back out

`zpool destroy STPL01` removes the pool **and everything on it**.

## Good to know

- A mirror survives one failed disk. It isn't a backup.
- Scrub the pool regularly with `zpool scrub STPL01` to catch errors early.

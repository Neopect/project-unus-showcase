# Making the NFS mount survive a reboot

*June 2026 · NFS, fstab, systemd* · [All write-ups](README.md)

This follows [Mounting a NAS share over NFS](nfs-mount.md).

## The problem

The share mounted fine by hand, but a manual mount is gone after a reboot. I needed it to come back by itself, without hanging the VM at startup if the NAS happened to be off.

## How I solved it

I took the command that worked and mapped it onto the fields in `/etc/fstab`:

| Field | Value | Why |
| --- | --- | --- |
| Device | `svnas01.home.arpa:/Books` | The server and share |
| Mount point | `/mnt/nfs/books` | Where it shows up locally |
| Type | `nfs` | |
| Options | `defaults,vers=4,_netdev,nofail` | NFS version, plus safe startup |
| Dump, pass | `0 0` | A client doesn't check a remote file system |

```text
svnas01.home.arpa:/Books /mnt/nfs/books nfs defaults,vers=4,_netdev,nofail  0 0
```

Then I tested it without rebooting:

```bash
umount /mnt/nfs/books     # start clean, or the next test proves nothing
systemctl daemon-reload   # have systemd re-read fstab
mount -a                  # mount everything that isn't mounted yet
findmnt /mnt/nfs/books    # confirm it came back
```

Then I tested it with a reboot as a last check to ensure startup order works.

## Mistakes and dead ends

- **I thought `daemon-reload` was the test.** It only re-reads the file. `mount -a` does the mounting.
- **I typed `deafults`.** Nothing warns you when you save the file. So testing with `mount -a` before a reboot saved me a heap of trouble.
- **I almost tested it while the share was still mounted.** `mount -a` skips anything already mounted, so it would have looked like a pass.

## What I took away

A test only counts if it could have failed. Two of my mistakes here would have given me a pass that meant nothing.

# Mounting a NAS share over NFS

*June 2026 · NFS, OpenMediaVault, Debian* · [All write-ups](README.md)

## The problem

I wanted SVAPP01 to use a folder on the NAS, shared over NFS. The first attempt failed:

```text
mount svnas01.home.arpa:/export/Books /mnt/nfs
mount: /mnt/nfs: fsconfig() failed: NFS: mount program didn't pass remote address.
```

The address was right there in the command, so the message didn't make much sense.

## How I solved it

1. **Checked the server.** `showmount -e svnas01.home.arpa` listed the share, so the NAS was reachable and sharing it.
2. **Checked DNS.** The name resolved correctly, and mounting by IP address failed the same way. That ruled DNS out.
3. **Read the kernel log.** `dmesg` showed NFS pieces loading at the moment I tried to mount, which pointed me at the client side.
4. **Fixed the client.** The `nfs-common` package wasn't installed on SVAPP01. After I installed it, the mount got as far as talking to the server.
5. **Fixed the path.** NFSv3 worked, but NFSv4 said `No such file or directory`. The two versions use different paths for the same share.

What finally worked:

```bash
# NFSv3 uses the server's real export path
mount -v -t nfs -o vers=3 192.168.8.22:/export/Books /mnt/nfs/books

# NFSv4 paths start from the server's NFS root, which here is /export
mount -v -t nfs -o vers=4 svnas01.home.arpa:/Books /mnt/nfs/books
```

## Mistakes and dead ends

- **I chased syntax first.** My `mount` options were written wrong, so I fixed them, and the original error came right back. The syntax was a problem, but the missing `nfs-common` package was the real cause.
- **I assumed the client was fine.** I'd seen the `mount.nfs` program on the system and took that to mean NFS was set up. I should have checked the package.
- **I took the error literally.** "Didn't pass remote address" sounds like DNS. Testing DNS was still worth it, because it let me cross it off.
- **`Device or resource busy` threw me off later on.** It was left over from trying the mount twice.

## What I took away

- Prove each layer works, one at a time: server, name resolution, client, then path.
- NFSv4 presents all of a server's shares as one tree. The path is relative to the top of that tree, so `/export/Books` becomes `/Books`.

Next I had to [make the mount survive a reboot](nfs-fstab.md).

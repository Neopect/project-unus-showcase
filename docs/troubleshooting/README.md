# Troubleshooting

[Back to the overview](../../README.md)

I write these up after I fix something, and I keep the dead ends in. The wrong turns are usually where I learned the most.

| Write-up | The short version |
| --- | --- |
| [Linkwarden 502 behind Caddy](linkwarden-502.md) | Declaring a Docker network isn't the same as attaching to it |
| [Mounting a NAS share over NFS](nfs-mount.md) | The error pointed at an address. The problem was the client software. |
| [Making the NFS mount survive a reboot](nfs-fstab.md) | Testing an fstab entry with `mount -a` before rebooting |

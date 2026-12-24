# Switch Proxmox to the no-subscription repositories

A new Proxmox install points at the paid repository, so updates fail with a 401 error if you don't have a subscription. This switches it to the free one. [All runbooks](README.md)

*Last tested May 2026, on Proxmox VE based on Debian 13 (trixie).*

## Steps

1. Turn off the enterprise repository by adding this line to `/etc/apt/sources.list.d/pve-enterprise.sources`:

   ```text
   Enabled: no
   ```

2. Create `/etc/apt/sources.list.d/proxmox.sources`:

   ```text
   Types: deb
   URIs: http://download.proxmox.com/debian/pve
   Suites: trixie
   Components: pve-no-subscription
   Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
   ```

3. Change `/etc/apt/sources.list.d/ceph.sources` to match:

   ```text
   Types: deb
   URIs: http://download.proxmox.com/debian/ceph-squid
   Suites: trixie
   Components: no-subscription
   Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
   ```

4. Update:

   ```bash
   apt-get update
   apt-get dist-upgrade
   ```

## Check that it worked

`apt-get update` finishes without a 401 error.

## Back out

Remove the `Enabled: no` line, delete `proxmox.sources`, and restore the original `ceph.sources`.

## Good to know

This is fine for a lab. A business should pay for the subscription and get the better-tested repository and support.

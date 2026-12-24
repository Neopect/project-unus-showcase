# Set a static IP on Debian

For Debian servers that use `/etc/network/interfaces`. [All runbooks](README.md)

## Before you start

- An address from the [IP plan](../architecture.md#network)
- Console access through Proxmox, in case the change cuts off SSH
- The interface name, from `ip -br link` (usually `ens18` on my VMs)

## Steps

1. Open the file:

   ```bash
   sudo nano /etc/network/interfaces
   ```

2. Set the interface. This is the example for SVNET01:

   ```text
   auto lo
   iface lo inet loopback

   auto ens18
   iface ens18 inet static
      address 192.168.8.21/24
      gateway 192.168.8.1
      dns-nameservers 192.168.8.1 1.1.1.1
   ```

   SVNET01 is the DNS server, so it doesn't point at itself here. Other lab machines should use Pi-hole at `192.168.8.21`.

3. Restart networking:

   ```bash
   sudo systemctl restart networking
   ```

## Check that it worked

- `ip -br a` shows the new address.
- `ping -c2 192.168.8.1` reaches the router.
- `getent hosts debian.org` resolves.

## Back out

Use the Proxmox console to restore the old settings, or switch back to DHCP with `iface ens18 inet dhcp`.

## Good to know

`dns-nameservers` only takes effect if `resolvconf` is installed. If it isn't, set the DNS server in `/etc/resolv.conf`. I ran into this on SVNET01.

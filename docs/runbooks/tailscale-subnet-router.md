# Set up a Tailscale subnet router

Gives my phone and laptop access to the whole lab from anywhere. The reasoning is in [decision 0004](../decisions/0004-tailscale-native.md). [All runbooks](README.md)

*Last tested October 2026.*

## Before you start

- A Tailscale account
- `sudo` on the Debian machine
- A phone with Tailscale installed, for testing over cellular

## Steps

1. Install Tailscale:

   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   systemctl status tailscaled
   ```

2. Let the machine forward traffic, and keep that setting after a reboot. This is the same as [the config file here](../../configs/tailscale/99-tailscale.conf):

   ```bash
   printf 'net.ipv4.ip_forward = 1\nnet.ipv6.conf.all.forwarding = 1\n' | sudo tee /etc/sysctl.d/99-tailscale.conf
   sudo systemctl restart systemd-sysctl
   cat /proc/sys/net/ipv4/ip_forward   # should print 1
   ```

3. Start it and offer the lab network. Open the link it prints to sign in:

   ```bash
   sudo tailscale up --advertise-routes=192.168.8.0/24
   ```

   Don't add `--accept-routes` on a machine that's already inside that network.

4. In the Tailscale admin console, approve the route for this machine and turn off its key expiry.
5. Under **DNS**, add `192.168.8.21` as a custom nameserver and turn on **Override DNS servers**.

## Check that it worked

On the phone, with Wi-Fi off:

- A lab page loads by its `192.168.8.x` address.
- Pi-hole's query log shows the phone's lookups.
- With Tailscale turned off, the same page **stops** loading. This proves the tunnel is what made it work.

## Back out

```bash
sudo tailscale set --advertise-routes=
sudo tailscale down
```

Then turn off **Override DNS servers** in the admin console.

## Good to know

- If the phone connects but lab addresses time out, check forwarding first. Docker turns it on while it's running, so a missing step 2 can stay hidden until Docker stops.
- Pi-hole has to accept queries from outside its own subnet. I set `FTLCONF_dns_listeningMode: 'ALL'` for that.

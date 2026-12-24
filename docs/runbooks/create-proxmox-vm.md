# Create a Proxmox VM

My standard recipe for a new Debian VM. [All runbooks](README.md)

## Before you start

- An installer ISO uploaded to the Proxmox node
- An address from the [IP plan](../architecture.md#network) and a name that follows `sv<role><number>`

## Steps

1. In the Proxmox web page, right-click the node and choose **Create VM**.
2. Work through the tabs:
   - **General:** set the name.
   - **OS:** pick the ISO.
   - **System:** leave the defaults.
   - **Disks:** pick the storage pool.
   - **CPU and memory:** start with 2 cores and 2048 MB, and raise them later if needed.
   - **Network:** `vmbr0`.
3. Leave **Start after created** off, review the settings, then create it.
4. Start the VM and run the installer from the console. Create a non-root user.
5. Save every password in the password manager during the install, never in the notes.
6. [Set a static IP](static-ip-debian.md).
7. Update and restart:

   ```bash
   sudo apt update && sudo apt full-upgrade -y && sudo reboot
   ```

8. Add the VM to the IP plan and to Pi-hole's local DNS records.

## Check that it worked

- The VM is reachable at its new address.
- Its name resolves: `dig @192.168.8.21 <name>.home.arpa +short`
- SSH works as the non-root user.

## Back out

Shut the VM down, remove it in Proxmox and free up the address in the IP plan.

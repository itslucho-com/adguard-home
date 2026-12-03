# 1. Create the container

AdGuard Home is a Linux service, so it goes in a **container (CT)**, same as Plex in #3. The CT uses the **Debian 13** template downloaded in #2.

DNS is lightweight: one core and half a gig of RAM are more than enough.

## In the web UI (Create CT)

| Tab | Setting | Value |
|---|---|---|
| General | CT ID / Hostname | `101` / `adguard` |
| General | Unprivileged container | ✅ (default) |
| General | Nesting | ✅ (Debian 13 needs it) |
| General | Password | a long one (only for the console) |
| General | SSH public key | your public key (mine lives on a YubiKey) |
| Template | Template | `debian-13-standard_…_amd64.tar.zst` |
| Disks | Storage / Size | `local-lvm` / `4` GB |
| CPU | Cores | `1` |
| Memory | Memory / Swap | `512` / `512` MB |
| Network | Bridge / IPv4 | `vmbr0` / static `192.168.1.53/24`, gateway `192.168.1.1` |
| Network | IPv6 | `SLAAC` (only if your network has IPv6) |
| Network | Firewall | ✅ **(keep it ticked: see step 3)** |

**Why a static IPv4:** it's the address the whole house will use as DNS. Pick one **outside** your router's DHCP range.

**Why SLAAC for IPv6:** the container builds its IPv6 address from the prefix your router announces. You'll put that address in the router in step 7. If your provider changes the prefix from time to time, that address changes too, and you'll have to update the router (see step 7).

## Same thing from the node shell

```bash
pveam list local                                   # find the exact template name
pct create 101 local:vztmpl/debian-13-standard_<version>_amd64.tar.zst \
  --hostname adguard --unprivileged 1 --features nesting=1 \
  --cores 1 --memory 512 --swap 512 \
  --rootfs local-lvm:4 \
  --net0 name=eth0,bridge=vmbr0,ip=192.168.1.53/24,gw=192.168.1.1,ip6=auto,firewall=1 \
  --ssh-public-keys /root/my_key.pub \
  --start 1
pct enter 101                                      # console as root inside the CT
passwd                                             # set root's password from inside
```

> When you create the network card from the shell, `firewall=1` is **not** added by default. Without it, the container firewall rules do nothing. Drop `ip6=auto` if your network has no IPv6.

Check the addresses from inside the container:

```bash
ip -4 addr show eth0      # 192.168.1.53
ip -6 addr show eth0      # look for the "scope global" address (not the fe80:: one)
```

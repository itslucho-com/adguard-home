# 7. The whole house: router DHCP and IPv6

So far only devices you point at `192.168.1.53` use AdGuard. To cover the **whole house** without touching any device, change **one place**: the router's **DHCP**, which hands each device its IP and its DNS when it connects.

## IPv4: the DHCP DNS

*Router → LAN → DHCP* (the name varies by model):

| Field | Value |
|---|---|
| Primary DNS | `192.168.1.53` (AdGuard) |
| Secondary DNS | **empty** |

> **Not** the WAN/Internet DNS field. That one is what the router itself uses; if you put AdGuard there, the router forwards everything and every query looks like it came from the router.

## IPv6: same thing, or devices skip AdGuard

If your network has IPv6, devices also get a DNS server over IPv6 (through router advertisements/RDNSS or DHCPv6). If you leave it as it comes, they ask your **provider's DNS over IPv6** and the blocking is skipped.

1. Get the container's global IPv6: `ip -6 addr show eth0` (the `scope global` one, not `fe80::`).
2. *Router → LAN → IPv6* (DHCPv6 / RA / RDNSS, depending on the model): set that address as the IPv6 DNS, and leave any secondary empty.

If your router doesn't let you set an IPv6 DNS:

- turn off the IPv6 DNS it announces, if there's an option for it; or
- use AdGuard Home's own DHCP server (*Settings → DHCP settings*) and turn off the router's; or
- as a last resort, turn off IPv6 on the LAN.

> If your provider changes your IPv6 prefix, the container's address changes too: update it in the router.

## Why no secondary DNS

"Secondary" sounds like a backup, but devices don't wait for the first one to fail: they **split their queries** between both. Whatever you block in AdGuard leaks through the second one. If your router forces you to fill it in, put AdGuard's IP again.

## Check it

On a phone: Wi-Fi off and on (to get the new DNS). The AdGuard dashboard starts counting.

On a Mac:

```bash
scutil --dns | grep nameserver     # only AdGuard's IPv4 and IPv6
```

## If the server goes down (emergency plan)

Everything at home now depends on this container. If it goes down, set Quad9 in the router while you fix it: `9.9.9.9` (IPv4) and `2620:fe::fe` (IPv6). Put AdGuard back when it's up.

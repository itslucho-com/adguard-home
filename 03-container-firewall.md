# 3. The container's own firewall

Same idea as in [#3](https://github.com/itslucho-com/plex-media-server/blob/main/03-container-firewall.md): the Datacenter rules protect the Proxmox hosts, not the guests. Each container has **its own firewall**, and it comes **off**.

The base rule: **everything that comes in is dropped, except what you allow.** That's what *Input Policy: DROP* means.

For a guest firewall to work you need **three switches**:

1. The Datacenter firewall turned on (done in #2).
2. *CT 101 → Firewall → Options → Firewall: Yes*.
3. The **Firewall** checkbox on the container's network card (*CT 101 → Network → net0*).

## Rules (CT 101 → Firewall → Add)

| Direction | Action | Protocol | Dest. port | Why |
|---|---|---|---|---|
| in | ACCEPT | tcp | `25953` | SSH (new port) |
| in | ACCEPT | tcp | `53` | DNS over TCP (big answers, some clients) |
| in | ACCEPT | udp | `53` | DNS (most queries) |
| in | ACCEPT | tcp | `80` | AdGuard web → redirected to HTTPS |
| in | ACCEPT | tcp | `443` | AdGuard web (HTTPS) |

Then *Options → Input Policy: DROP* (check it; it's the guest default), *NDP: Yes* (default; IPv6 needs it to find neighbors) and *Firewall: Yes*.

**No rule for port 3000.** AdGuard's setup wizard uses it only once, and step 4 reaches it through an SSH tunnel, so it never has to be opened.

Rules with no source or destination address apply to **IPv4 and IPv6**.

Proxmox stores it in `/etc/pve/firewall/101.fw`: see [`config/pve-firewall/101.fw.example`](config/pve-firewall/101.fw.example).

## Port 53 never goes to the internet

On a home network I leave these rules open to any source, and **none of these ports is opened to the internet on the router**. An open DNS resolver answers anyone, and attackers use that to flood third parties with big answers (DNS amplification). See [CISA: DNS Amplification Attacks](https://www.cisa.gov/ncas/alerts/TA13-088A).

**IPv6:** with SLAAC the container has a globally routable address. Home routers usually block incoming IPv6 connections by default; check that yours does. To be stricter, limit the source of these rules to your LAN (an IP set with your IPv4 network and your IPv6 prefix).

## Locked out by the firewall?

The Proxmox web UI runs on the host, so it keeps working: turn the container firewall off in *CT 101 → Firewall → Options*, fix the rules and turn it on again.

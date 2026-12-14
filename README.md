# adguard-home

AdGuard Home in a Proxmox VE 9 container (LXC): network-wide ad and tracker blocking for every device at home, encrypted Quad9 upstream over IPv4 and IPv6, HaGeZi blocklists, local DNS rewrites, HTTPS with a wildcard certificate and blocked services. **Homelab From Scratch #4.**

- 🎬 Video: https://www.youtube.com/watch?v=iD0Y8N2F8N0 (YouTube, in Spanish with an English audio track)
- 📖 Written guide: https://www.itslucho.com/writing/adguard-home-on-proxmox/ (English) · https://www.itslucho.com/es/writing/adguard-home-en-proxmox/ (Spanish)

## The series

1. [proxmox-setup](https://github.com/itslucho-com/proxmox-setup): install Proxmox on an old server.
2. [proxmox-hardening](https://github.com/itslucho-com/proxmox-hardening): secure Proxmox (firewall, SSH with a hardware key, fail2ban, certificate, first images).
3. [plex-media-server](https://github.com/itslucho-com/plex-media-server): your own "Netflix" at home with Plex, in a container.
4. **adguard-home** (this repo): your own DNS for the whole house, in a container.

This repo assumes you already followed #2 and #3: the Datacenter firewall is on, the Debian 13 container template is downloaded, you know the fast hardening of a container and you have a certificate for your domain.

## Before you start

> [!WARNING]
> This setup is for **your home network**. **Never** forward port 53 (or 80/443) on your router to the internet: an open DNS resolver gets used to attack other people (DNS amplification).
> With IPv6 the container gets a **public** address: make sure your router's firewall blocks incoming IPv6 connections (most do by default).
> Before touching the firewall or SSH, keep a session open (or the Proxmox console) so you can't lock yourself out.

**Example values used in this repo.** Replace them with yours:

| What | Example |
|---|---|
| Container ID | `101` |
| Container hostname | `adguard` |
| Container IP / gateway | `192.168.1.53/24` / `192.168.1.1` |
| Container IPv6 | SLAAC (from the router) |
| SSH port (container) | `25953` |
| User | `itslucho` |
| Domains | `adguard.itslucho.com`, `plex.itslucho.com`, `pve.itslucho.com` |
| Other hosts | Proxmox `192.168.1.10`, Plex `192.168.1.50` |
| Certificate files | `itslucho-fullchain.pem`, `itslucho.key` |

## Recommended order

1. [Create the container](01-create-container.md)
2. [Harden the container](02-harden-container.md) (fast version of #2)
3. [The container's own firewall](03-container-firewall.md)
4. [Install AdGuard Home](04-install-adguard-home.md) (setup wizard through an SSH tunnel)
5. [Upstream: encrypted Quad9](05-upstream-quad9.md)
6. [Blocklists](06-blocklists.md)
7. [The whole house: router DHCP and IPv6](07-router-dhcp-ipv6.md)
8. [Home names and a padlock: DNS rewrites + HTTPS](08-dns-rewrites-and-https.md)
9. [Query log and statistics](09-query-log-and-stats.md)
10. [Blocked services and safe search](10-blocked-services-and-safe-search.md)
11. [What skips DNS filtering](11-what-skips-dns-filtering.md) (extra, not in the video)

## Repo layout

```
config/
├── adguard/blocklists.txt            # the two HaGeZi lists I add (raw URLs)
├── adguard/bootstrap.txt             # Quad9 bootstrap servers, IPv4 + IPv6
├── adguard/rewrites.example.md       # DNS rewrites: one per name, no wildcard
├── adguard/upstreams.txt             # Quad9 over DoH + DoT
├── fail2ban/jail.local-sshd.conf     # [sshd] jail with the new port
├── pve-firewall/101.fw.example       # container firewall as Proxmox stores it
└── ssh/sshd_config-hardening.conf    # SSH settings used in the video
```

## License

[MIT](LICENSE). Blocklists by [HaGeZi](https://github.com/hagezi/dns-blocklists) (GPL-3.0); this repo only links to them.

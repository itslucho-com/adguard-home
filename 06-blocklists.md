# 6. Blocklists

A blocklist is only useful while it's up to date. AdGuard comes with **AdGuard DNS filter** turned on (*Filters → DNS blocklists*). I add two lists from [HaGeZi's DNS blocklists](https://github.com/hagezi/dns-blocklists), a project on GitHub that keeps them updated all the time.

| List | What it blocks | URL ([`config/adguard/blocklists.txt`](config/adguard/blocklists.txt)) |
|---|---|---|
| **Multi PRO** | ads, trackers, telemetry | `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt` |
| **Threat Intelligence Feeds (mini)** | malware, phishing, scams | `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/tif.mini.txt` |

*Filters → DNS blocklists → Add blocklist → Add a custom list*: a name and the URL, once per list.

## Why TIF mini

The full Threat Intelligence Feeds list is huge. HaGeZi's own README says AdGuard Home needs **at least 2 GB of RAM** for the full TIF and **1 GB** for the medium one. This container has 512 MB, so I use **mini**. With more RAM, switch to `tif.medium.txt` or `tif.txt`.

Check memory after a day: *CT 101 → Summary* in Proxmox.

## Keep them fresh

*Settings → General settings → Filters update interval*: **12 hours**. AdGuard downloads the lists again on its own.

## Dangerous sites

*Settings → General settings → Use AdGuard browsing security web service*: ✅.

## More lists isn't better

- Every list uses memory.
- Overlapping lists add little and raise the chance of breaking a page.
- If something stops working: *Query log* → find the blocked domain → **Unblock**. That adds an allow rule in *Filters → Custom filtering rules*.

## Other good options

- HaGeZi also has **Light**, **Normal**, **Pro++** and **Ultimate** levels: pick **one** level, not several.
- [OISD](https://oisd.nl): a single big list that aims for zero breakage.
- [StevenBlack/hosts](https://github.com/StevenBlack/hosts): classic hosts-format list.
- *Add blocklist → Choose from the list* in AdGuard: lists curated by AdGuard ([HostlistsRegistry](https://github.com/AdguardTeam/HostlistsRegistry)).
